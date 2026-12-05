## aui-perf nightly record

_84 points · 2026-09-03T05:27:14.273Z to 2026-12-05T13:37:06.034Z · latest runner: AMD EPYC 7763 64-Core Processor · Node v26.14.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 838.72µs | -2.0% | +76.8% ⚠︎ | 371.34µs | 878.77µs | 20 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.269ms | +0.8% | +68.1% ⚠︎ | 516.00µs | 1.269ms | 20 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 52.64µs | -8.2% | +65.1% ⚠︎ | 23.60µs | 58.39µs | 20 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 600.10µs | -9.8% | +69.0% ⚠︎ | 283.89µs | 684.93µs | 20 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 9.459ms | -7.7% | +61.2% ⚠︎ | 4.419ms | 10.600ms | 20 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 264.46µs | -6.3% | +83.4% ⚠︎ | 118.58µs | 289.54µs | 20 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.364ms | -9.4% | +65.2% ⚠︎ | 1.102ms | 2.673ms | 20 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 9.286ms | -10.9% | +51.6% ⚠︎ | 4.374ms | 10.547ms | 20 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 9.46µs | -7.7% | +54.5% ⚠︎ | 4.36µs | 10.25µs | 20 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 84.75µs | +1.7% | +69.2% ⚠︎ | 36.02µs | 87.97µs | 20 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 336.81µs | +3.3% | +85.8% ⚠︎ | 141.91µs | 348.01µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 135.39µs | +25.9% |  | 35.87µs | 142.03µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 89.11µs | +37.9% |  | 17.71µs | 89.11µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 97.66µs | +52.4% |  | 16.08µs | 97.66µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 349.05µs | +8.9% |  | 123.04µs | 349.05µs | 20 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 71.88µs | -2.3% | +77.7% ⚠︎ | 30.82µs | 76.80µs | 20 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 814.65µs | +18.3% | +117.0% ⚠︎ | 302.91µs | 814.65µs | 20 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 10.45µs | +2.0% | +72.3% ⚠︎ | 3.81µs | 10.47µs | 20 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 86.75µs | +4.6% | +66.0% ⚠︎ | 32.90µs | 86.75µs | 20 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 731.93µs | -3.1% | +80.7% ⚠︎ | 285.79µs | 779.49µs | 20 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 5.834ms | -4.2% | +41.3% ⚠︎ | 2.554ms | 6.149ms | 20 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 23.186ms | -3.9% | +52.0% ⚠︎ | 9.985ms | 24.407ms | 20 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 3.851ms | -6.0% |  | 2.086ms | 4.387ms | 7 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 104.591ms | +2.9% |  | 62.415ms | 110.796ms | 7 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 17.845ms | -4.8% |  | 12.031ms | 20.271ms | 7 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 296.89µs | -17.7% | +25.1% ⚠︎ | 141.46µs | 366.16µs | 20 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.816ms | -19.0% | +17.0% ⚠︎ | 1.346ms | 3.549ms | 20 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 11.168ms | -19.9% | +16.6% ⚠︎ | 5.326ms | 14.192ms | 20 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 263.38µs | -7.4% | +53.8% ⚠︎ | 106.15µs | 292.71µs | 20 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.175ms | -6.3% | +96.6% ⚠︎ | 786.03µs | 2.447ms | 20 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 78.32µs | +10.9% | +116.8% ⚠︎ | 26.72µs | 78.32µs | 20 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 809.66µs | +12.7% | +115.2% ⚠︎ | 278.76µs | 809.66µs | 20 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 4.194ms | +9.0% | +109.5% ⚠︎ | 1.498ms | 4.194ms | 20 |
| external-message-conversion › core: external message tool results › 100 matches | 92.37µs | +20.3% | +138.2% ⚠︎ | 30.49µs | 92.37µs | 20 |
| external-message-conversion › core: external message tool results › 1000 matches | 928.63µs | +19.0% | +130.5% ⚠︎ | 310.12µs | 928.63µs | 20 |
| external-message-conversion › core: external message tool results › 5000 matches | 4.935ms | +15.5% | +128.7% ⚠︎ | 1.644ms | 4.935ms | 20 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 41.54µs | +2.9% | +87.6% ⚠︎ | 16.04µs | 42.88µs | 20 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 410.28µs | +3.2% | +95.7% ⚠︎ | 158.01µs | 423.12µs | 20 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 2.147ms | -2.1% | +98.7% ⚠︎ | 851.76µs | 2.231ms | 20 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.26µs | -8.0% | +72.7% ⚠︎ | 0.11µs | 0.29µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.47µs | -4.3% | +90.7% ⚠︎ | 0.20µs | 0.49µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.49µs | -0.7% | +30.6% ⚠︎ | 1.09µs | 2.55µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.65µs | -7.3% | +75.7% ⚠︎ | 0.27µs | 0.70µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 3.49µs | -0.6% | +110.4% ⚠︎ | 1.38µs | 3.51µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 32.31µs | +5.4% | +113.7% ⚠︎ | 12.04µs | 32.31µs | 20 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 144.34µs | -1.2% | +53.7% ⚠︎ | 59.12µs | 148.42µs | 20 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 810.55µs | -11.5% | +79.0% ⚠︎ | 346.91µs | 916.29µs | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.801ms | +2.8% | +91.8% ⚠︎ | 1.133ms | 2.839ms | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 207.08µs | +11.1% | +123.3% ⚠︎ | 79.58µs | 208.98µs | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 3.769ms | +2.3% | +115.8% ⚠︎ | 1.498ms | 3.904ms | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 512.83µs | +4.0% | +100.4% ⚠︎ | 211.20µs | 516.21µs | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 710.67µs | +1.5% | +101.4% ⚠︎ | 288.59µs | 738.31µs | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 7.923ms | +7.2% | +113.3% ⚠︎ | 3.149ms | 8.120ms | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 931.69µs | +16.4% | +122.1% ⚠︎ | 319.48µs | 941.46µs | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 24.073ms | -0.1% | +109.7% ⚠︎ | 8.393ms | 25.457ms | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 3.655ms | -6.4% | +93.8% ⚠︎ | 1.456ms | 3.906ms | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.771ms | -0.1% | +115.4% ⚠︎ | 1.041ms | 2.860ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 3.140ms | +4.2% | +99.4% ⚠︎ | 1.186ms | 3.532ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 3.307ms | +1.3% | +94.4% ⚠︎ | 1.335ms | 3.813ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 21.173ms | +1.5% | +77.0% ⚠︎ | 9.073ms | 22.986ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 22.352ms | -0.4% | +64.4% ⚠︎ | 10.256ms | 24.553ms | 20 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.613ms | +6.7% | +129.7% ⚠︎ | 440.23µs | 1.659ms | 20 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 3.196ms | +5.2% | +108.6% ⚠︎ | 1.050ms | 3.633ms | 20 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 10.334ms | +3.7% | +47.0% ⚠︎ | 4.115ms | 11.468ms | 20 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.869ms | +57.7% | +42.6% ⚠︎ | 1.109ms | 1.869ms | 20 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 2.922ms | +58.7% | +92.5% ⚠︎ | 1.027ms | 2.922ms | 20 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 8.718ms | +105.5% | +177.5% ⚠︎ | 2.593ms | 8.718ms | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 319.34µs | -5.8% | +54.5% ⚠︎ | 114.09µs | 364.98µs | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.722ms | -6.0% | +13.2% ⚠︎ | 1.069ms | 2.948ms | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 300.032ms | -5.0% | +63.0% ⚠︎ | 115.765ms | 315.896ms | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 12.637ms | -9.0% | +31.5% ⚠︎ | 5.344ms | 13.881ms | 20 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 2.21µs | -5.8% | +74.9% ⚠︎ | 1.00µs | 2.38µs | 20 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 9.35µs | -12.4% | +9.7% | 4.82µs | 10.92µs | 20 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 43.98µs | -7.3% | +32.9% ⚠︎ | 16.92µs | 48.41µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 6.43µs | +7.2% | +54.1% ⚠︎ | 3.08µs | 7.33µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 20.77µs | -14.7% | -1.7% | 12.03µs | 24.35µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 62.60µs | +8.6% | +38.5% ⚠︎ | 30.35µs | 72.69µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 256.62µs | -26.2% | +4.8% | 138.29µs | 347.79µs | 20 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 7.364ms | +12.9% | +61.9% ⚠︎ | 1.854ms | 8.611ms | 20 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 47.587ms | +13.9% | +67.5% ⚠︎ | 13.949ms | 56.308ms | 20 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 472.704ms | +8.6% | +28.3% ⚠︎ | 182.087ms | 561.414ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 739.21µs | +15.0% | +173.6% ⚠︎ | 185.96µs | 739.21µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 965.43µs | -0.6% | +101.3% ⚠︎ | 315.10µs | 1.039ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 4.386ms | -8.3% | +39.3% ⚠︎ | 1.423ms | 5.904ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 680.76µs | +14.8% | +139.7% ⚠︎ | 180.48µs | 680.76µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.584ms | +3.3% | +91.6% ⚠︎ | 534.65µs | 1.857ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 16.339ms | +7.3% | -7.1% | 4.782ms | 20.626ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 679.82µs | +14.5% | +138.8% ⚠︎ | 165.84µs | 710.78µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 1.237ms | -3.2% | +131.8% ⚠︎ | 365.89µs | 1.290ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 8.466ms | -22.9% | -26.1% ⚠︎ | 2.541ms | 15.089ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 355.32µs | +17.8% | +152.8% ⚠︎ | 84.15µs | 355.32µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 661.24µs | +17.8% | +145.4% ⚠︎ | 176.94µs | 661.24µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 3.233ms | -1.7% | +47.2% ⚠︎ | 1.158ms | 5.662ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 39.43µs | +98.9% | +308.5% ⚠︎ | 6.31µs | 39.43µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 53.83µs | +47.6% | +160.1% ⚠︎ | 14.38µs | 53.83µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 284.61µs | -1.2% | +99.5% ⚠︎ | 101.89µs | 288.07µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 909.49µs | +38.7% | +273.6% ⚠︎ | 172.05µs | 909.49µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.337ms | +5.2% | +92.0% ⚠︎ | 369.62µs | 1.337ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 9.450ms | +3.9% | -37.2% ⚠︎ | 2.728ms | 13.244ms | 20 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 255.76µs | -7.0% | +76.1% ⚠︎ | 108.91µs | 274.93µs | 20 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 2.137ms | -8.9% | +62.2% ⚠︎ | 999.64µs | 2.346ms | 20 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 1.083ms | -8.9% | +70.7% ⚠︎ | 503.83µs | 1.189ms | 20 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 308.27µs | -6.7% | +81.7% ⚠︎ | 125.86µs | 330.48µs | 20 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.532ms | -7.7% | +61.2% ⚠︎ | 1.148ms | 2.744ms | 20 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.301ms | -7.2% | +62.5% ⚠︎ | 583.09µs | 1.402ms | 20 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 345.81µs | +0.4% | +103.5% ⚠︎ | 146.98µs | 356.77µs | 20 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 26.009ms | +0.0% | +69.1% ⚠︎ | 10.932ms | 28.310ms | 20 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 665.749ms | -17.5% | +60.1% ⚠︎ | 294.483ms | 810.218ms | 20 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 237.31µs | -1.7% | +76.8% ⚠︎ | 93.28µs | 243.98µs | 20 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.822ms | -4.3% | +57.3% ⚠︎ | 786.61µs | 1.911ms | 20 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 944.69µs | -3.7% | +49.8% ⚠︎ | 391.90µs | 981.25µs | 20 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 208.51µs | +2.4% |  | 98.43µs | 215.84µs | 16 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 943.01µs | +1.4% |  | 457.68µs | 1.006ms | 16 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 235.68µs | +4.0% |  | 108.43µs | 237.00µs | 16 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 1.012ms | +1.2% |  | 481.00µs | 1.038ms | 16 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 3.529ms | -7.2% | +60.4% ⚠︎ | 1.509ms | 4.032ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 3.549ms | -8.6% | +80.7% ⚠︎ | 1.517ms | 3.883ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 3.516ms | -7.1% | +75.0% ⚠︎ | 1.464ms | 3.908ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 3.711ms | -1.3% | +101.7% ⚠︎ | 1.368ms | 4.087ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 2.194ms | -10.3% | +72.8% ⚠︎ | 866.42µs | 2.503ms | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 3.322ms | -4.8% | +89.7% ⚠︎ | 1.394ms | 3.535ms | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 3.352ms | -3.5% | +99.1% ⚠︎ | 1.382ms | 3.549ms | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 274.17µs | -11.2% | +51.8% ⚠︎ | 113.51µs | 308.72µs | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 146.95µs | +21.0% | +100.0% ⚠︎ | 64.09µs | 153.96µs | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.759ms | -5.2% | +103.0% ⚠︎ | 736.21µs | 1.901ms | 20 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.973ms | -5.8% | +91.5% ⚠︎ | 756.24µs | 2.155ms | 20 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 2.113ms | -3.0% | +105.8% ⚠︎ | 763.62µs | 2.307ms | 20 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 53.38µs | +10.9% | +82.5% ⚠︎ | 21.24µs | 55.97µs | 20 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 53.35µs | +5.3% | +74.6% ⚠︎ | 21.99µs | 56.01µs | 20 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 68.93µs | -8.7% | +46.9% ⚠︎ | 32.23µs | 75.53µs | 20 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.512ms | -2.9% | +77.4% ⚠︎ | 635.40µs | 1.717ms | 20 |

informational; points come from different runners of the same class, so read trends, not single deltas.
