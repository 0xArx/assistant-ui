## aui-perf nightly record

_87 points · 2026-09-03T05:27:14.273Z to 2026-12-08T15:46:26.524Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.14.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 556.30µs | -35.0% | +49.8% ⚠︎ | 375.95µs | 878.77µs | 20 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 835.65µs | -33.6% | +53.6% ⚠︎ | 516.00µs | 1.269ms | 20 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 33.75µs | -41.1% | +35.3% ⚠︎ | 23.73µs | 58.39µs | 20 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 365.01µs | -45.1% | +23.6% ⚠︎ | 287.24µs | 684.93µs | 20 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.653ms | -44.8% | +21.2% ⚠︎ | 4.498ms | 10.600ms | 20 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 150.90µs | -46.5% | +21.2% ⚠︎ | 119.90µs | 289.54µs | 20 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.392ms | -46.6% | +21.8% ⚠︎ | 1.120ms | 2.673ms | 20 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.616ms | -46.1% | +20.1% ⚠︎ | 4.535ms | 10.547ms | 20 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.65µs | -35.1% | +50.2% ⚠︎ | 4.37µs | 10.25µs | 20 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 55.63µs | -33.3% | +45.7% ⚠︎ | 37.34µs | 87.97µs | 20 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 215.39µs | -34.0% | +50.4% ⚠︎ | 146.96µs | 348.01µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 64.66µs | -39.9% | +70.9% ⚠︎ | 35.87µs | 142.03µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 34.14µs | -47.2% | +86.9% ⚠︎ | 17.71µs | 89.11µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 36.78µs | -42.6% | +105.1% ⚠︎ | 16.08µs | 97.66µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 215.29µs | -32.8% | +67.1% ⚠︎ | 123.04µs | 349.05µs | 20 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 50.01µs | -32.0% | +48.1% ⚠︎ | 30.82µs | 76.80µs | 20 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 456.76µs | -33.6% | +40.9% ⚠︎ | 302.91µs | 814.65µs | 20 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.97µs | -32.0% | +61.5% ⚠︎ | 3.81µs | 10.47µs | 20 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 54.25µs | -34.6% | +50.9% ⚠︎ | 32.90µs | 86.75µs | 20 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 431.93µs | -42.8% | +51.1% ⚠︎ | 289.62µs | 779.49µs | 20 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.652ms | -40.0% | +42.3% ⚠︎ | 2.626ms | 6.149ms | 20 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.357ms | -40.5% | +43.8% ⚠︎ | 10.385ms | 24.407ms | 20 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.734ms | -33.3% |  | 2.086ms | 4.387ms | 10 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 71.865ms | -29.3% |  | 62.415ms | 110.796ms | 10 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 12.904ms | -31.2% |  | 12.031ms | 20.271ms | 10 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 173.28µs | -52.0% | +22.5% ⚠︎ | 153.48µs | 366.16µs | 20 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 1.621ms | -53.4% | +17.8% ⚠︎ | 1.496ms | 3.549ms | 20 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 6.373ms | -54.3% | +17.6% ⚠︎ | 5.949ms | 14.192ms | 20 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 224.19µs | -21.2% | +111.2% ⚠︎ | 109.13µs | 292.71µs | 20 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.625ms | -30.0% | +82.0% ⚠︎ | 786.03µs | 2.447ms | 20 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 49.20µs | -30.4% | +55.2% ⚠︎ | 26.72µs | 78.32µs | 20 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 502.99µs | -30.0% | +60.3% ⚠︎ | 278.76µs | 809.66µs | 20 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.723ms | -29.2% | +67.9% ⚠︎ | 1.498ms | 4.194ms | 20 |
| external-message-conversion › core: external message tool results › 100 matches | 62.13µs | -19.1% | +64.2% ⚠︎ | 30.49µs | 92.37µs | 20 |
| external-message-conversion › core: external message tool results › 1000 matches | 641.20µs | -17.8% | +67.3% ⚠︎ | 310.12µs | 928.63µs | 20 |
| external-message-conversion › core: external message tool results › 5000 matches | 3.514ms | -17.8% | +73.9% ⚠︎ | 1.644ms | 4.935ms | 20 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 27.62µs | -31.6% | +45.1% ⚠︎ | 16.04µs | 42.88µs | 20 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 265.53µs | -33.2% | +40.4% ⚠︎ | 158.01µs | 423.12µs | 20 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.462ms | -33.4% | +42.3% ⚠︎ | 851.76µs | 2.231ms | 20 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.18µs | -38.7% | +52.5% ⚠︎ | 0.11µs | 0.29µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.30µs | -38.1% | +52.3% ⚠︎ | 0.20µs | 0.49µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.58µs | -37.2% | +41.6% ⚠︎ | 1.12µs | 2.55µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.38µs | -44.9% | +41.6% ⚠︎ | 0.30µs | 0.70µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.41µs | -31.4% | +60.9% ⚠︎ | 1.38µs | 3.51µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 20.44µs | -33.3% | +50.9% ⚠︎ | 12.04µs | 32.31µs | 20 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 117.11µs | -19.8% | +62.7% ⚠︎ | 59.12µs | 148.42µs | 20 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 688.21µs | -24.9% | +66.7% ⚠︎ | 346.91µs | 916.29µs | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.011ms | -26.2% | +45.9% ⚠︎ | 1.133ms | 2.839ms | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.58µs | -36.4% | +48.4% ⚠︎ | 80.92µs | 208.98µs | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.570ms | -30.2% | +43.8% ⚠︎ | 1.498ms | 3.904ms | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 351.16µs | -28.8% | +53.0% ⚠︎ | 211.20µs | 516.21µs | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 502.12µs | -28.3% | +50.4% ⚠︎ | 288.59µs | 738.31µs | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.190ms | -29.8% | +27.9% ⚠︎ | 3.149ms | 8.120ms | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 480.70µs | -39.9% | +49.9% ⚠︎ | 361.74µs | 941.46µs | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 15.163ms | -37.1% | +47.0% ⚠︎ | 8.393ms | 25.457ms | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.395ms | -38.7% | +52.7% ⚠︎ | 1.456ms | 3.906ms | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.802ms | -35.0% | +59.8% ⚠︎ | 1.041ms | 2.860ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.083ms | -30.9% | +58.7% ⚠︎ | 1.186ms | 3.532ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.227ms | -31.8% | +50.3% ⚠︎ | 1.335ms | 3.813ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.630ms | -34.7% | +40.3% ⚠︎ | 9.073ms | 22.986ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.845ms | -33.8% | +35.2% ⚠︎ | 10.256ms | 24.553ms | 20 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.200ms | -20.6% | +123.9% ⚠︎ | 440.23µs | 1.659ms | 20 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.015ms | -33.7% | +72.2% ⚠︎ | 1.050ms | 3.633ms | 20 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 7.199ms | -27.8% | +61.0% ⚠︎ | 4.115ms | 11.468ms | 20 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.534ms | +29.4% | +37.8% ⚠︎ | 1.132ms | 1.869ms | 20 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.992ms | +8.2% | +80.5% ⚠︎ | 1.027ms | 2.922ms | 20 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 6.068ms | +43.0% | +111.6% ⚠︎ | 2.787ms | 8.718ms | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 216.58µs | -36.1% | +81.7% ⚠︎ | 114.09µs | 364.98µs | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.887ms | -34.8% | +69.7% ⚠︎ | 1.069ms | 2.948ms | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 190.684ms | -39.6% | +47.3% ⚠︎ | 115.765ms | 315.896ms | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 8.938ms | -35.6% | +60.8% ⚠︎ | 5.344ms | 13.881ms | 20 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.38µs | -41.3% | +38.3% ⚠︎ | 1.01µs | 2.38µs | 20 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.98µs | -44.0% | +8.1% | 4.82µs | 10.92µs | 20 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 27.49µs | -42.1% | +10.9% ⚠︎ | 16.92µs | 48.41µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.72µs | -21.3% | +44.5% ⚠︎ | 3.71µs | 7.33µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 16.32µs | -33.0% | +19.4% ⚠︎ | 12.03µs | 24.35µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.78µs | -20.6% | +45.6% ⚠︎ | 36.48µs | 72.69µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 182.75µs | -47.5% | +24.7% ⚠︎ | 138.29µs | 347.79µs | 20 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.679ms | -28.3% | +128.2% ⚠︎ | 1.854ms | 8.611ms | 20 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 28.763ms | -31.1% | +106.2% ⚠︎ | 13.959ms | 56.308ms | 20 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 358.994ms | -17.5% | +93.8% ⚠︎ | 207.959ms | 561.414ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 358.54µs | -44.2% | +75.2% ⚠︎ | 186.07µs | 739.21µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 633.75µs | -34.8% | +73.4% ⚠︎ | 315.10µs | 1.039ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.199ms | -33.2% | +78.4% ⚠︎ | 1.423ms | 5.904ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 351.14µs | -40.8% | +73.2% ⚠︎ | 180.48µs | 680.76µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.157ms | -24.6% | +83.0% ⚠︎ | 534.65µs | 1.857ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 10.076ms | -33.8% | +83.0% ⚠︎ | 4.782ms | 20.626ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 362.90µs | -38.9% | +85.4% ⚠︎ | 165.84µs | 710.78µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 858.52µs | -32.8% | +81.7% ⚠︎ | 365.89µs | 1.290ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.408ms | -50.7% | +67.5% ⚠︎ | 2.541ms | 15.089ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 175.89µs | -41.7% | +105.8% ⚠︎ | 84.15µs | 355.32µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 384.21µs | -31.6% | +92.9% ⚠︎ | 176.94µs | 661.24µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.421ms | -26.4% | +60.2% ⚠︎ | 1.158ms | 5.662ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 16.03µs | -19.1% | +138.9% ⚠︎ | 6.31µs | 39.43µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 26.98µs | -26.0% | +75.0% ⚠︎ | 14.38µs | 53.83µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 211.67µs | -26.5% | +62.0% ⚠︎ | 101.89µs | 288.07µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 511.31µs | -22.0% | +155.8% ⚠︎ | 179.29µs | 909.49µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.059ms | -16.6% | +140.8% ⚠︎ | 369.62µs | 1.337ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 6.175ms | -32.1% | +81.8% ⚠︎ | 2.728ms | 13.244ms | 20 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 159.04µs | -42.2% | +35.2% ⚠︎ | 108.91µs | 274.93µs | 20 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.422ms | -39.3% | +34.2% ⚠︎ | 1.002ms | 2.346ms | 20 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 722.64µs | -39.2% | +34.1% ⚠︎ | 506.55µs | 1.189ms | 20 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 185.46µs | -43.9% | +43.8% ⚠︎ | 128.47µs | 330.48µs | 20 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.644ms | -40.1% | +41.6% ⚠︎ | 1.160ms | 2.744ms | 20 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 825.54µs | -41.1% | +41.3% ⚠︎ | 585.67µs | 1.402ms | 20 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 239.01µs | -30.6% | +36.5% ⚠︎ | 146.98µs | 356.77µs | 20 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 18.090ms | -30.4% | +46.4% ⚠︎ | 10.972ms | 28.310ms | 20 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 670.591ms | -16.9% | +50.5% ⚠︎ | 294.483ms | 810.218ms | 20 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 136.74µs | -43.4% | +42.8% ⚠︎ | 98.43µs | 243.98µs | 20 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.122ms | -41.1% | +38.9% ⚠︎ | 845.25µs | 1.911ms | 20 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 574.61µs | -41.4% | +38.3% ⚠︎ | 431.23µs | 981.25µs | 20 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 161.49µs | -20.7% |  | 98.43µs | 215.84µs | 19 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 730.79µs | -21.4% |  | 457.68µs | 1.006ms | 19 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 176.87µs | -21.9% |  | 108.43µs | 237.00µs | 19 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 807.00µs | -19.3% |  | 481.00µs | 1.038ms | 19 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.297ms | -39.6% | +31.3% ⚠︎ | 1.509ms | 4.032ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.326ms | -40.1% | +33.1% ⚠︎ | 1.517ms | 3.883ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.278ms | -39.8% | +35.1% ⚠︎ | 1.464ms | 3.908ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.179ms | -42.0% | +50.4% ⚠︎ | 1.368ms | 4.087ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.482ms | -39.4% | +54.1% ⚠︎ | 866.42µs | 2.503ms | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.170ms | -37.8% | +45.1% ⚠︎ | 1.394ms | 3.535ms | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.193ms | -36.9% | +46.0% ⚠︎ | 1.382ms | 3.549ms | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 209.33µs | -32.2% | +77.1% ⚠︎ | 113.51µs | 308.72µs | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 92.67µs | -23.7% | +43.9% ⚠︎ | 64.18µs | 153.96µs | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.122ms | -39.5% | +40.3% ⚠︎ | 736.21µs | 1.901ms | 20 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.314ms | -37.3% | +53.5% ⚠︎ | 756.24µs | 2.155ms | 20 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.372ms | -37.1% | +54.0% ⚠︎ | 763.62µs | 2.307ms | 20 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 30.83µs | -35.9% | +45.2% ⚠︎ | 21.71µs | 55.97µs | 20 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 33.64µs | -33.6% | +53.0% ⚠︎ | 22.31µs | 56.01µs | 20 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 56.29µs | -25.5% | +63.4% ⚠︎ | 32.78µs | 75.53µs | 20 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 960.93µs | -38.3% | +44.5% ⚠︎ | 635.40µs | 1.717ms | 20 |

informational; points come from different runners of the same class, so read trends, not single deltas.
