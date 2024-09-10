```java
package io.github.oldmanpushcart.demo.dashscope4j;

import io.github.oldmanpushcart.dashscope4j.DashScopeClient;
import io.github.oldmanpushcart.dashscope4j.audio.asr.RecognitionModel;
import io.github.oldmanpushcart.dashscope4j.audio.asr.RecognitionOptions;
import io.github.oldmanpushcart.dashscope4j.audio.asr.RecognitionRequest;
import io.github.oldmanpushcart.dashscope4j.audio.asr.RecognitionResponse;
import io.github.oldmanpushcart.dashscope4j.audio.tts.SpeechSynthesisModel;
import io.github.oldmanpushcart.dashscope4j.audio.tts.SpeechSynthesisOptions;
import io.github.oldmanpushcart.dashscope4j.audio.tts.SpeechSynthesisRequest;
import io.github.oldmanpushcart.dashscope4j.base.exchange.Exchange;
import io.github.oldmanpushcart.dashscope4j.base.exchange.ExchangeListeners;
import io.github.oldmanpushcart.dashscope4j.chat.ChatModel;
import io.github.oldmanpushcart.dashscope4j.chat.ChatOptions;
import io.github.oldmanpushcart.dashscope4j.chat.ChatRequest;
import io.github.oldmanpushcart.dashscope4j.chat.ChatResponse;
import io.github.oldmanpushcart.dashscope4j.chat.message.Message;
import io.github.oldmanpushcart.dashscope4j.util.Buildable;
import io.github.oldmanpushcart.dashscope4j.util.ExceptionUtils;
import io.github.oldmanpushcart.dashscope4j.util.FlowPublishers;

import javax.sound.sampled.*;
import java.io.EOFException;
import java.io.IOException;
import java.net.http.WebSocketHandshakeException;
import java.nio.ByteBuffer;
import java.nio.channels.ReadableByteChannel;
import java.nio.channels.WritableByteChannel;
import java.time.Duration;
import java.util.List;
import java.util.concurrent.*;
import java.util.concurrent.locks.LockSupport;

public class VoiceIntelligentAgent {

    private final DashScopeClient client;
    private final TargetDataLine target;
    private final SourceDataLine source;
    private final BlockingQueue<String> sentenceQueue = new LinkedBlockingQueue<>();

    private VoiceIntelligentAgent(Builder builder) {
        this.client = builder.client;
        this.target = builder.target;
        this.source = builder.source;
    }

    /**
     * @return 创建语音识别服务连接，并返回一个数据交换通道
     */
    public CompletionStage<Exchange<RecognitionRequest, RecognitionResponse>> connectRecognition() {
        return client.audio()
                .recognition(RecognitionRequest.newBuilder()
                        .model(RecognitionModel.PARAFORMER_REALTIME_V1)
                        .option(RecognitionOptions.SAMPLE_RATE, (int)target.getFormat().getSampleRate())
                        .option(RecognitionOptions.FORMAT, RecognitionRequest.Format.PCM)
                        .option(RecognitionOptions.ENABLE_DISFLUENCY_REMOVAL, true)
                        .build()
                )

                /*
                 * 与语音识别服务建立双向数据交换，并将识别结果输出到队列中
                 */
                .exchange(Exchange.Mode.DUPLEX, ExchangeListeners.ofConsume((response) -> {
                    final var sentence = response.output().sentence();
                    if (sentence.isEnd()) {
                        //noinspection ResultOfMethodCallIgnored
                        sentenceQueue.offer(sentence.text());
                    }
                }))

                /*
                 * 音频输入源数据流入到数据交换通道，
                 * 这里的将会阻塞异步操作，直到发送失败
                 */
                .thenCompose(exchange -> exchange.writeByteBufferPublisher(FlowPublishers.fromByteChannel(
                        wrapAsReadableByteChannel(target),
                        target.getBufferSize()
                )))

                /*
                 * 处理所有的失败情况
                 * 1. 网络失败则重新连接，每次重试间隔10s
                 * 2. 鉴权失败、音频输入失败等原因都会抛出异常，放弃重试
                 */
                .exceptionallyCompose(ex -> {

                    // ws握手失败，HTTP应答为401，说明是鉴权失败
                    if (ExceptionUtils.isCauseBy(ex, WebSocketHandshakeException.class, wsEx -> wsEx.getResponse().statusCode() == 401)) {
                        return CompletableFuture.failedFuture(
                                new RuntimeException(
                                        "Authentication failed, please check your API key",
                                        ex
                                ));
                    }

                    // 休眠10s后，再次重新发起连接
                    System.err.println("Connection interrupted, retry in 10 seconds...");
                    ex.printStackTrace(System.err);
                    LockSupport.parkUntil(System.currentTimeMillis() + Duration.ofSeconds(10).toMillis());
                    return connectRecognition();

                });
    }

    /**
     * 翻译句子
     *
     * @param sentence 句子
     * @return 翻译结果
     */
    private CompletionStage<Flow.Publisher<ChatResponse>> translate(String sentence) {
        final var request = ChatRequest.newBuilder()
                .model(ChatModel.QWEN_TURBO)
                .option(ChatOptions.ENABLE_INCREMENTAL_OUTPUT, true)
                .appendMessages(List.of(
                        Message.ofSystem("""
                                Task Description:
                                
                                Translate between Chinese and English
                                Translate to English if input is in Chinese
                                Translate to Chinese if input is in English
                                Instructions:
                                
                                Convert spoken language to formal written style
                                Output translation only, without additional explanations
                                One sentence per line
                                Examples:
                                
                                Input: Hello!
                                Output:
                                你好
                                
                                Input: 我是中国人。我喜欢喝茶。
                                Output:
                                I am Chinese.
                                I like drinking tea.
                                """),
                        Message.ofUser(sentence)
                ))
                .build();
        return client.chat(request).flow();
    }

    /**
     * 语音合成
     *
     * @param publisher 翻译结果流
     * @return 合成结果
     */
    private CompletionStage<?> synthesis(Flow.Publisher<ChatResponse> publisher) {

        final var request = SpeechSynthesisRequest.newBuilder()
                .model(SpeechSynthesisModel.COSYVOICE_LONGXIAOCHUN_V1)
                .option(SpeechSynthesisOptions.SAMPLE_RATE, (int)source.getFormat().getSampleRate())
                .option(SpeechSynthesisOptions.FORMAT, SpeechSynthesisRequest.Format.PCM)
                .build();

        final var dataPublisher = FlowPublishers.mapOneToOne(publisher, response ->
                SpeechSynthesisRequest.newBuilder(request)
                        .text(response.output().best().message().text())
                        .build());

        return client.audio().synthesis(request)
                .exchange(Exchange.Mode.DUPLEX, ExchangeListeners.ofByteChannel(wrapAsWritableByteChannel(source)))
                .thenCompose(exchange -> exchange.writeDataPublisher(dataPublisher))
                .thenCompose(Exchange::finishing)
                .thenCompose(Exchange::closeFuture);

    }

    public void execute() {

        target.start();
        source.start();
        final var thread = Thread.currentThread();

        connectRecognition()
                .thenCompose(Exchange::closeFuture)
                .whenComplete((v, ex) -> thread.interrupt());

        while (!thread.isInterrupted()) {
            try {
                final var sentence = sentenceQueue.take();
                CompletableFuture.completedFuture(sentence)
                        .thenCompose(this::translate)
                        .thenCompose(this::synthesis)
                        .thenAccept(unused -> source.drain())
                        .toCompletableFuture()
                        .join();
            } catch (InterruptedException e) {
                break;
            }
        }

        // 释放所有资源
        target.stop();
        source.stop();

    }

    public static void main(String... args) throws LineUnavailableException {

        final var executor = Executors.newFixedThreadPool(20);
        final var client = DashScopeClient.newBuilder()
                .ak("sk-***")
                .executor(executor)
                .timeout(Duration.ofMillis(5000))
                .build();

        final var format = new AudioFormat(16000, 16, 1, true, false);

        try (final var target = AudioSystem.getTargetDataLine(format);
             final var source = AudioSystem.getSourceDataLine(format);) {

            target.open(format);
            source.open(format);

            VoiceIntelligentAgent.newBuilder()
                    .client(client)
                    .source(source)
                    .target(target)
                    .build()
                    .execute();

        }


    }

    public static Builder newBuilder() {
        return new Builder();
    }

    private static ReadableByteChannel wrapAsReadableByteChannel(TargetDataLine line) {
        return new ReadableByteChannel() {

            @Override
            public synchronized int read(ByteBuffer dst) {
                final var read = line.read(dst.array(), dst.position(), dst.remaining());
                dst.position(dst.position() + read);
                return read;
            }

            @Override
            public boolean isOpen() {
                return line.isOpen();
            }

            @Override
            public void close() {
                line.close();
            }

        };
    }

    private static WritableByteChannel wrapAsWritableByteChannel(SourceDataLine line) {
        return new WritableByteChannel() {

            private final int frameSize = line.getFormat().getFrameSize();
            private final ByteBuffer buffer = ByteBuffer.allocate(line.getBufferSize());

            @Override
            public synchronized int write(ByteBuffer src) throws IOException {
                final var total = buffer.remaining();

                /*
                 * 音频数据存在粘包问题，写入音频数据通道的数据必须为音频帧的整数倍，否则会报错
                 * 这里使用一个大小和音频缓冲大小相同的缓冲区来解决这个问题
                 */
                while (src.hasRemaining()) {

                    /*
                     * 先写入音频输出缓冲区，
                     * 利用缓冲区来抵消粘包问题
                     */
                    buffer.put(src);

                    /*
                     * 如果缓冲区已满或者缓冲区当前大小为帧大小的整数倍，则写入音频数据
                     * 否则你会听到“咔哒、咔哒”的异常声音
                     */
                    if (buffer.remaining() == 0 || buffer.remaining() % frameSize == 0) {
                        buffer.flip();
                        while (buffer.hasRemaining()) {
                            final var written = line.write(buffer.array(), buffer.position(), buffer.remaining());
                            if (written == -1) {
                                throw new EOFException("Unexpected end of data reached during write to speaker");
                            }
                            buffer.position(buffer.position() + written);
                        }
                        buffer.clear();
                    }

                }
                return total;
            }

            @Override
            public boolean isOpen() {
                return line.isOpen();
            }

            @Override
            public void close() {
                line.close();
            }

        };
    }


    public static class Builder implements Buildable<VoiceIntelligentAgent, Builder> {

        private DashScopeClient client;
        private TargetDataLine target;
        private SourceDataLine source;

        public Builder client(DashScopeClient client) {
            this.client = client;
            return this;
        }

        public Builder target(TargetDataLine target) {
            this.target = target;
            return this;
        }

        public Builder source(SourceDataLine source) {
            this.source = source;
            return this;
        }

        @Override
        public VoiceIntelligentAgent build() {
            return new VoiceIntelligentAgent(this);
        }

    }

}

```