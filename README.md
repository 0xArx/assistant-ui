## aui-perf nightly record

_86 points · 2026-09-03T05:27:14.273Z to 2026-12-07T15:44:19.800Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.14.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 560.82µs | -34.5% | +50.2% ⚠︎ | 371.34µs | 878.77µs | 20 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 858.69µs | -31.8% | +63.1% ⚠︎ | 516.00µs | 1.269ms | 20 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 37.47µs | -34.6% | +48.0% ⚠︎ | 23.73µs | 58.39µs | 20 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 374.62µs | -43.7% | +24.8% ⚠︎ | 287.24µs | 684.93µs | 20 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.868ms | -42.7% | +23.9% ⚠︎ | 4.498ms | 10.600ms | 20 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 154.58µs | -45.2% | +21.2% ⚠︎ | 119.90µs | 289.54µs | 20 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.419ms | -45.6% | +20.4% ⚠︎ | 1.120ms | 2.673ms | 20 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.752ms | -44.8% | +22.3% ⚠︎ | 4.535ms | 10.547ms | 20 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.57µs | -35.8% | +50.7% ⚠︎ | 4.37µs | 10.25µs | 20 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 55.60µs | -33.3% | +54.3% ⚠︎ | 37.34µs | 87.97µs | 20 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 220.08µs | -32.5% | +55.1% ⚠︎ | 143.17µs | 348.01µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 65.76µs | -38.9% | +73.6% ⚠︎ | 35.87µs | 142.03µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 34.17µs | -47.1% | +83.3% ⚠︎ | 17.71µs | 89.11µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 34.60µs | -46.0% | +90.4% ⚠︎ | 16.08µs | 97.66µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 205.29µs | -36.0% | +47.0% ⚠︎ | 123.04µs | 349.05µs | 20 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 49.72µs | -32.4% | +52.8% ⚠︎ | 30.82µs | 76.80µs | 20 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 456.67µs | -33.7% | +44.8% ⚠︎ | 302.91µs | 814.65µs | 20 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.90µs | -32.6% | +57.2% ⚠︎ | 3.81µs | 10.47µs | 20 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 53.80µs | -35.1% | +52.0% ⚠︎ | 32.90µs | 86.75µs | 20 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 430.78µs | -43.0% | +50.7% ⚠︎ | 285.79µs | 779.49µs | 20 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.659ms | -39.9% | +43.3% ⚠︎ | 2.566ms | 6.149ms | 20 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.228ms | -41.0% | +41.4% ⚠︎ | 9.985ms | 24.407ms | 20 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.713ms | -33.8% |  | 2.086ms | 4.387ms | 9 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 67.108ms | -34.0% |  | 62.415ms | 110.796ms | 9 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 12.880ms | -31.3% |  | 12.031ms | 20.271ms | 9 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 173.75µs | -51.8% | +21.1% ⚠︎ | 141.46µs | 366.16µs | 20 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 1.614ms | -53.6% | +19.8% ⚠︎ | 1.375ms | 3.549ms | 20 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 6.354ms | -54.4% | +19.3% ⚠︎ | 5.418ms | 14.192ms | 20 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 214.63µs | -24.6% | +90.1% ⚠︎ | 106.15µs | 292.71µs | 20 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.500ms | -35.3% | +72.4% ⚠︎ | 786.03µs | 2.447ms | 20 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 49.15µs | -30.4% | +63.7% ⚠︎ | 26.72µs | 78.32µs | 20 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 506.00µs | -29.6% | +66.9% ⚠︎ | 278.76µs | 809.66µs | 20 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.752ms | -28.5% | +75.6% ⚠︎ | 1.498ms | 4.194ms | 20 |
| external-message-conversion › core: external message tool results › 100 matches | 62.36µs | -18.8% | +71.9% ⚠︎ | 30.49µs | 92.37µs | 20 |
| external-message-conversion › core: external message tool results › 1000 matches | 650.35µs | -16.7% | +75.9% ⚠︎ | 310.12µs | 928.63µs | 20 |
| external-message-conversion › core: external message tool results › 5000 matches | 3.532ms | -17.3% | +81.5% ⚠︎ | 1.644ms | 4.935ms | 20 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 28.11µs | -30.4% | +48.6% ⚠︎ | 16.04µs | 42.88µs | 20 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 267.81µs | -32.7% | +46.3% ⚠︎ | 158.01µs | 423.12µs | 20 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.488ms | -32.2% | +48.8% ⚠︎ | 851.76µs | 2.231ms | 20 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.17µs | -39.0% | +47.5% ⚠︎ | 0.11µs | 0.29µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.31µs | -37.6% | +49.0% ⚠︎ | 0.20µs | 0.49µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.59µs | -36.8% | +45.6% ⚠︎ | 1.11µs | 2.55µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.39µs | -44.1% | +43.4% ⚠︎ | 0.27µs | 0.70µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.32µs | -34.0% | +56.8% ⚠︎ | 1.38µs | 3.51µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 20.25µs | -33.9% | +51.3% ⚠︎ | 12.04µs | 32.31µs | 20 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 115.78µs | -20.8% | +58.4% ⚠︎ | 59.12µs | 148.42µs | 20 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 639.45µs | -30.2% | +53.7% ⚠︎ | 346.91µs | 916.29µs | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.973ms | -27.6% | +44.8% ⚠︎ | 1.133ms | 2.839ms | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.06µs | -36.6% | +48.4% ⚠︎ | 79.93µs | 208.98µs | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.580ms | -29.9% | +45.2% ⚠︎ | 1.498ms | 3.904ms | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 346.65µs | -29.7% | +48.5% ⚠︎ | 211.20µs | 516.21µs | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 502.38µs | -28.2% | +47.0% ⚠︎ | 288.59µs | 738.31µs | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.780ms | -21.8% | +41.4% ⚠︎ | 3.149ms | 8.120ms | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 485.09µs | -39.4% | +51.8% ⚠︎ | 320.59µs | 941.46µs | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 15.037ms | -37.6% | +45.6% ⚠︎ | 8.393ms | 25.457ms | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.372ms | -39.3% | +45.2% ⚠︎ | 1.456ms | 3.906ms | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.786ms | -35.6% | +57.9% ⚠︎ | 1.041ms | 2.860ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.085ms | -30.9% | +57.4% ⚠︎ | 1.186ms | 3.532ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.254ms | -31.0% | +50.0% ⚠︎ | 1.335ms | 3.813ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.648ms | -34.6% | +41.9% ⚠︎ | 9.073ms | 22.986ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.735ms | -34.3% | +32.3% ⚠︎ | 10.256ms | 24.553ms | 20 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.222ms | -19.2% | +128.8% ⚠︎ | 440.23µs | 1.659ms | 20 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.044ms | -32.7% | +74.4% ⚠︎ | 1.050ms | 3.633ms | 20 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 7.001ms | -29.8% | +56.1% ⚠︎ | 4.115ms | 11.468ms | 20 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.538ms | +29.7% | +38.7% ⚠︎ | 1.113ms | 1.869ms | 20 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.980ms | +7.5% | +76.5% ⚠︎ | 1.027ms | 2.922ms | 20 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 6.141ms | +44.7% | +102.2% ⚠︎ | 2.787ms | 8.718ms | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 208.79µs | -38.4% | +72.9% ⚠︎ | 114.09µs | 364.98µs | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.771ms | -38.8% | +58.4% ⚠︎ | 1.069ms | 2.948ms | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 187.243ms | -40.7% | +48.4% ⚠︎ | 115.765ms | 315.896ms | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 8.556ms | -38.4% | +52.5% ⚠︎ | 5.344ms | 13.881ms | 20 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.36µs | -42.2% | +33.8% ⚠︎ | 1.00µs | 2.38µs | 20 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.44µs | -49.0% | +0.1% | 4.82µs | 10.92µs | 20 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 26.34µs | -44.5% | +7.3% | 16.92µs | 48.41µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.70µs | -21.6% | +52.4% ⚠︎ | 3.27µs | 7.33µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 15.80µs | -35.1% | +14.1% ⚠︎ | 12.03µs | 24.35µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.77µs | -20.6% | +50.8% ⚠︎ | 31.45µs | 72.69µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 177.17µs | -49.1% | +27.4% ⚠︎ | 138.29µs | 347.79µs | 20 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.622ms | -29.1% | +124.1% ⚠︎ | 1.854ms | 8.611ms | 20 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 27.165ms | -35.0% | +94.6% ⚠︎ | 13.949ms | 56.308ms | 20 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 330.425ms | -24.1% | +81.5% ⚠︎ | 185.247ms | 561.414ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 434.63µs | -32.4% | +111.4% ⚠︎ | 186.07µs | 739.21µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 710.41µs | -26.9% | +93.9% ⚠︎ | 315.10µs | 1.039ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.069ms | -35.9% | +83.1% ⚠︎ | 1.423ms | 5.904ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 402.76µs | -32.1% | +93.0% ⚠︎ | 180.48µs | 680.76µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.178ms | -23.1% | +82.4% ⚠︎ | 534.65µs | 1.857ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 9.480ms | -37.7% | +75.9% ⚠︎ | 4.782ms | 20.626ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 379.22µs | -36.1% | +91.8% ⚠︎ | 165.84µs | 710.78µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 936.52µs | -26.7% | +102.5% ⚠︎ | 365.89µs | 1.290ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 6.238ms | -43.2% | +96.4% ⚠︎ | 2.541ms | 15.089ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 166.38µs | -44.8% | +96.1% ⚠︎ | 84.15µs | 355.32µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 418.23µs | -25.5% | +104.2% ⚠︎ | 176.94µs | 661.24µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.895ms | -12.0% | +100.7% ⚠︎ | 1.158ms | 5.662ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 16.11µs | -18.7% | +132.1% ⚠︎ | 6.31µs | 39.43µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 27.57µs | -24.4% | +74.6% ⚠︎ | 14.38µs | 53.83µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 211.74µs | -26.5% | +60.7% ⚠︎ | 101.89µs | 288.07µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 538.92µs | -17.8% | +173.7% ⚠︎ | 179.29µs | 909.49µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 928.84µs | -26.9% | +102.7% ⚠︎ | 369.62µs | 1.337ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 6.440ms | -29.2% | +88.0% ⚠︎ | 2.728ms | 13.244ms | 20 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 159.82µs | -41.9% | +37.7% ⚠︎ | 108.91µs | 274.93µs | 20 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.480ms | -36.9% | +39.6% ⚠︎ | 1.002ms | 2.346ms | 20 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 733.79µs | -38.3% | +37.0% ⚠︎ | 506.55µs | 1.189ms | 20 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 183.04µs | -44.6% | +45.4% ⚠︎ | 128.47µs | 330.48µs | 20 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.593ms | -41.9% | +37.7% ⚠︎ | 1.160ms | 2.744ms | 20 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 812.87µs | -42.0% | +39.4% ⚠︎ | 584.45µs | 1.402ms | 20 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 238.34µs | -30.8% | +40.1% ⚠︎ | 146.98µs | 356.77µs | 20 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 18.151ms | -30.2% | +49.5% ⚠︎ | 10.972ms | 28.310ms | 20 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 675.601ms | -16.3% | +54.2% ⚠︎ | 294.483ms | 810.218ms | 20 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 134.45µs | -44.3% | +44.1% ⚠︎ | 95.75µs | 243.98µs | 20 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.096ms | -42.4% | +39.4% ⚠︎ | 807.81µs | 1.911ms | 20 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 558.00µs | -43.1% | +42.4% ⚠︎ | 415.46µs | 981.25µs | 20 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 160.25µs | -21.3% |  | 98.43µs | 215.84µs | 18 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 745.28µs | -19.8% |  | 457.68µs | 1.006ms | 18 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 177.61µs | -21.6% |  | 108.43µs | 237.00µs | 18 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 801.82µs | -19.8% |  | 481.00µs | 1.038ms | 18 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.306ms | -39.4% | +37.2% ⚠︎ | 1.509ms | 4.032ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.305ms | -40.6% | +36.1% ⚠︎ | 1.517ms | 3.883ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.259ms | -40.3% | +35.8% ⚠︎ | 1.464ms | 3.908ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.187ms | -41.8% | +56.5% ⚠︎ | 1.368ms | 4.087ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.490ms | -39.1% | +49.0% ⚠︎ | 866.42µs | 2.503ms | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.182ms | -37.4% | +50.2% ⚠︎ | 1.394ms | 3.535ms | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.124ms | -38.9% | +44.3% ⚠︎ | 1.382ms | 3.549ms | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 220.56µs | -28.6% | +93.5% ⚠︎ | 113.51µs | 308.72µs | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 94.61µs | -22.1% | +47.6% ⚠︎ | 64.18µs | 153.96µs | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.144ms | -38.3% | +51.2% ⚠︎ | 736.21µs | 1.901ms | 20 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.278ms | -39.0% | +50.2% ⚠︎ | 756.24µs | 2.155ms | 20 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.340ms | -38.5% | +49.9% ⚠︎ | 763.62µs | 2.307ms | 20 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 30.79µs | -36.0% | +40.8% ⚠︎ | 21.24µs | 55.97µs | 20 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 33.43µs | -34.0% | +51.8% ⚠︎ | 21.99µs | 56.01µs | 20 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 54.17µs | -28.3% | +56.1% ⚠︎ | 32.78µs | 75.53µs | 20 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 962.50µs | -38.2% | +40.6% ⚠︎ | 635.40µs | 1.717ms | 20 |

informational; points come from different runners of the same class, so read trends, not single deltas.
