## aui-perf nightly record

_89 points · 2026-09-03T05:27:14.273Z to 2026-12-10T19:58:05.480Z · latest runner: AMD EPYC 9V74 80-Core Processor · Node v26.14.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 696.79µs | -18.6% | -19.2% ⚠︎ | 441.03µs | 878.77µs | 20 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.046ms | -16.9% | -13.9% ⚠︎ | 668.50µs | 1.269ms | 20 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 42.65µs | -25.6% | -23.4% ⚠︎ | 30.40µs | 58.39µs | 20 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 503.15µs | -24.3% | -20.4% ⚠︎ | 352.64µs | 684.93µs | 20 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 7.744ms | -24.4% | -20.7% ⚠︎ | 5.516ms | 10.600ms | 20 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 209.00µs | -25.9% | -24.4% ⚠︎ | 148.03µs | 289.54µs | 20 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.942ms | -25.5% | -21.3% ⚠︎ | 1.371ms | 2.673ms | 20 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 7.704ms | -26.1% | -20.7% ⚠︎ | 5.451ms | 10.547ms | 20 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 8.16µs | -20.3% | -16.2% ⚠︎ | 5.29µs | 10.25µs | 20 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 69.06µs | -17.1% | -20.2% ⚠︎ | 43.62µs | 87.97µs | 20 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 272.11µs | -16.6% | -20.9% ⚠︎ | 172.08µs | 348.01µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 86.42µs | -19.6% | -39.2% ⚠︎ | 49.12µs | 141.65µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 50.94µs | -21.2% | -36.9% ⚠︎ | 25.29µs | 89.11µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 52.90µs | -17.5% | -34.9% ⚠︎ | 26.09µs | 97.66µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 250.77µs | -21.8% | -21.9% ⚠︎ | 151.36µs | 349.05µs | 20 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 62.46µs | -15.1% | -16.4% ⚠︎ | 38.43µs | 76.80µs | 20 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 509.48µs | -26.0% | -24.6% ⚠︎ | 406.32µs | 814.65µs | 20 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 8.10µs | -21.0% | -17.4% ⚠︎ | 5.10µs | 10.47µs | 20 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 65.84µs | -20.6% | -20.0% ⚠︎ | 43.75µs | 86.75µs | 20 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 577.96µs | -23.5% | -22.1% ⚠︎ | 368.53µs | 779.49µs | 20 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 4.960ms | -18.6% | -17.3% ⚠︎ | 3.258ms | 6.149ms | 20 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 19.796ms | -17.9% | -17.1% ⚠︎ | 12.946ms | 24.407ms | 20 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.926ms | -28.6% |  | 2.086ms | 4.387ms | 12 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 92.359ms | -9.1% |  | 60.345ms | 110.796ms | 12 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 14.020ms | -25.2% |  | 11.893ms | 20.271ms | 12 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 249.17µs | -30.9% | -28.9% ⚠︎ | 172.17µs | 366.16µs | 20 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.433ms | -30.0% | -26.9% ⚠︎ | 1.603ms | 3.549ms | 20 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 9.664ms | -30.6% | -26.8% ⚠︎ | 6.307ms | 14.192ms | 20 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 216.55µs | -23.9% | -21.3% ⚠︎ | 134.05µs | 292.71µs | 20 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.417ms | -38.9% | -22.7% ⚠︎ | 809.35µs | 2.447ms | 20 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 55.93µs | -20.8% | -19.2% ⚠︎ | 33.02µs | 78.32µs | 20 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 567.12µs | -21.0% | -19.3% ⚠︎ | 340.20µs | 809.66µs | 20 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 3.000ms | -22.1% | -18.6% ⚠︎ | 1.840ms | 4.194ms | 20 |
| external-message-conversion › core: external message tool results › 100 matches | 68.73µs | -10.5% | -13.6% ⚠︎ | 37.74µs | 92.37µs | 20 |
| external-message-conversion › core: external message tool results › 1000 matches | 702.44µs | -10.0% | -11.5% ⚠︎ | 383.15µs | 928.63µs | 20 |
| external-message-conversion › core: external message tool results › 5000 matches | 3.729ms | -12.7% | -10.3% ⚠︎ | 2.003ms | 4.935ms | 20 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 31.22µs | -22.7% | -26.0% ⚠︎ | 19.93µs | 42.88µs | 20 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 301.92µs | -24.1% | -28.1% ⚠︎ | 191.62µs | 423.12µs | 20 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.597ms | -27.2% | -27.4% ⚠︎ | 1.030ms | 2.231ms | 20 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.22µs | -24.2% | -21.7% ⚠︎ | 0.14µs | 0.29µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.36µs | -25.8% | -21.4% ⚠︎ | 0.24µs | 0.49µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.15µs | -14.3% | -11.0% ⚠︎ | 1.43µs | 2.55µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.49µs | -29.1% | -24.9% ⚠︎ | 0.35µs | 0.70µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.59µs | -26.3% | -25.0% ⚠︎ | 1.64µs | 3.51µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 23.28µs | -24.0% | -26.7% ⚠︎ | 14.52µs | 32.31µs | 20 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 114.85µs | -21.4% | -20.4% ⚠︎ | 89.29µs | 148.42µs | 20 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 621.47µs | -32.2% | -23.6% ⚠︎ | 443.75µs | 916.29µs | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.123ms | -22.1% | -24.7% ⚠︎ | 1.333ms | 2.839ms | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 161.11µs | -13.6% | -22.1% ⚠︎ | 97.05µs | 208.98µs | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.765ms | -24.9% | -25.2% ⚠︎ | 1.758ms | 3.904ms | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 391.73µs | -20.5% | -23.8% ⚠︎ | 247.12µs | 516.21µs | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 507.07µs | -27.6% | -29.1% ⚠︎ | 349.75µs | 738.31µs | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 6.120ms | -17.2% | -22.9% ⚠︎ | 3.744ms | 8.120ms | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 766.02µs | -4.3% | -18.0% ⚠︎ | 440.10µs | 941.46µs | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 15.840ms | -34.3% | -34.4% ⚠︎ | 10.436ms | 25.457ms | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.734ms | -30.0% | -26.6% ⚠︎ | 1.738ms | 3.906ms | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.973ms | -28.9% | -24.0% ⚠︎ | 1.348ms | 2.860ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.443ms | -19.0% | -20.9% ⚠︎ | 1.452ms | 3.532ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.524ms | -22.7% | -24.0% ⚠︎ | 1.649ms | 3.813ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 17.243ms | -17.4% | -18.9% ⚠︎ | 10.834ms | 22.986ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 17.831ms | -20.5% | -21.9% ⚠︎ | 12.228ms | 24.553ms | 20 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.151ms | -23.9% | -24.8% ⚠︎ | 745.44µs | 1.659ms | 20 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.317ms | -23.7% | -27.5% ⚠︎ | 1.409ms | 3.633ms | 20 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 7.995ms | -19.8% | -24.9% ⚠︎ | 5.386ms | 11.468ms | 20 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.420ms | +19.8% | +19.3% ⚠︎ | 1.132ms | 1.869ms | 20 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 2.227ms | +20.9% | +10.2% ⚠︎ | 1.175ms | 2.922ms | 20 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 6.730ms | +58.6% | +36.9% ⚠︎ | 2.839ms | 8.718ms | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 254.60µs | -24.9% | -20.9% ⚠︎ | 181.25µs | 364.98µs | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.236ms | -22.8% | -14.3% ⚠︎ | 1.526ms | 2.948ms | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 230.042ms | -27.2% | -21.4% ⚠︎ | 147.209ms | 315.896ms | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 10.568ms | -23.9% | -16.8% ⚠︎ | 7.597ms | 13.881ms | 20 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.86µs | -20.7% | -15.8% ⚠︎ | 1.19µs | 2.38µs | 20 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 9.64µs | -9.7% | -7.9% | 5.41µs | 10.92µs | 20 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 37.71µs | -20.6% | -10.9% ⚠︎ | 17.97µs | 48.41µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 7.24µs | +20.6% | +12.5% ⚠︎ | 4.54µs | 7.33µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 19.72µs | -19.0% | -6.3% | 13.52µs | 24.35µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 72.54µs | +25.9% | +15.6% ⚠︎ | 41.11µs | 72.69µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 233.38µs | -32.9% | -15.8% ⚠︎ | 177.17µs | 347.79µs | 20 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.801ms | -26.4% | -31.9% ⚠︎ | 3.559ms | 8.611ms | 20 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 31.327ms | -25.0% | -36.2% ⚠︎ | 23.987ms | 56.308ms | 20 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 402.579ms | -7.5% | -19.4% ⚠︎ | 293.989ms | 561.414ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 434.97µs | -32.3% | -30.7% ⚠︎ | 235.26µs | 739.21µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 671.72µs | -30.9% | -26.0% ⚠︎ | 392.21µs | 1.039ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.428ms | -28.4% | -8.0% | 1.957ms | 5.904ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 426.67µs | -28.1% | -28.4% ⚠︎ | 254.39µs | 680.76µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.195ms | -22.1% | -26.8% ⚠︎ | 691.39µs | 1.857ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 10.207ms | -33.0% | -40.5% ⚠︎ | 6.974ms | 20.626ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 433.00µs | -27.1% | -30.4% ⚠︎ | 227.25µs | 710.78µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 917.98µs | -28.2% | -18.4% ⚠︎ | 498.33µs | 1.290ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 8.254ms | -24.8% | -19.0% ⚠︎ | 3.434ms | 15.089ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 218.91µs | -27.4% | -29.7% ⚠︎ | 119.13µs | 355.32µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 417.98µs | -25.5% | -23.0% ⚠︎ | 237.16µs | 661.24µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.295ms | -30.2% | -24.0% ⚠︎ | 1.711ms | 5.662ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 22.30µs | +12.5% | -5.6% | 8.85µs | 39.43µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 32.64µs | -10.5% | -19.0% ⚠︎ | 18.40µs | 53.83µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 229.06µs | -20.5% | -16.7% ⚠︎ | 135.77µs | 288.07µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 562.82µs | -14.1% | -16.1% ⚠︎ | 271.33µs | 909.49µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 929.18µs | -26.9% | -26.0% ⚠︎ | 490.81µs | 1.337ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 9.126ms | +0.4% | -19.8% ⚠︎ | 3.802ms | 13.244ms | 20 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 197.70µs | -28.1% | -23.4% ⚠︎ | 137.38µs | 274.93µs | 20 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.723ms | -26.5% | -22.6% ⚠︎ | 1.240ms | 2.346ms | 20 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 871.14µs | -26.7% | -22.7% ⚠︎ | 624.63µs | 1.189ms | 20 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 243.43µs | -26.3% | -19.2% ⚠︎ | 168.74µs | 330.48µs | 20 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.133ms | -22.3% | -15.9% ⚠︎ | 1.500ms | 2.744ms | 20 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.073ms | -23.5% | -17.0% ⚠︎ | 765.75µs | 1.402ms | 20 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 264.90µs | -23.1% | -23.8% ⚠︎ | 179.59µs | 356.77µs | 20 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 20.757ms | -20.2% | -21.3% ⚠︎ | 13.578ms | 28.310ms | 20 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 488.275ms | -39.5% | -27.6% ⚠︎ | 382.869ms | 810.218ms | 20 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 190.86µs | -21.0% | -19.0% ⚠︎ | 128.43µs | 243.98µs | 20 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.551ms | -18.5% | -15.8% ⚠︎ | 1.048ms | 1.911ms | 20 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 797.57µs | -18.7% | -15.3% ⚠︎ | 537.61µs | 981.25µs | 20 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 166.18µs | -18.4% | -20.1% ⚠︎ | 98.43µs | 215.84µs | 20 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 756.99µs | -18.6% | -23.3% ⚠︎ | 457.68µs | 1.006ms | 20 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 187.53µs | -17.2% | -18.7% ⚠︎ | 108.43µs | 237.00µs | 20 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 816.16µs | -18.4% | -19.2% ⚠︎ | 481.00µs | 1.038ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.736ms | -28.1% | -23.2% ⚠︎ | 1.925ms | 4.032ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.688ms | -30.8% | -24.8% ⚠︎ | 1.934ms | 3.883ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.650ms | -30.0% | -24.9% ⚠︎ | 1.818ms | 3.908ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.728ms | -27.4% | -26.8% ⚠︎ | 1.844ms | 4.087ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.686ms | -31.1% | -24.1% ⚠︎ | 1.145ms | 2.503ms | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.586ms | -25.9% | -22.0% ⚠︎ | 1.809ms | 3.535ms | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.635ms | -24.1% | -20.6% ⚠︎ | 1.705ms | 3.549ms | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 197.41µs | -36.1% | -21.9% ⚠︎ | 145.08µs | 308.72µs | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 108.76µs | -10.5% | -24.4% ⚠︎ | 78.05µs | 153.96µs | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.342ms | -27.6% | -22.7% ⚠︎ | 921.60µs | 1.901ms | 20 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.420ms | -32.2% | -28.5% ⚠︎ | 932.57µs | 2.155ms | 20 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.504ms | -31.0% | -30.4% ⚠︎ | 984.54µs | 2.307ms | 20 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 38.99µs | -19.0% | -27.9% ⚠︎ | 27.07µs | 55.97µs | 20 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 40.51µs | -20.1% | -25.4% ⚠︎ | 28.81µs | 56.01µs | 20 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 53.97µs | -28.5% | -24.2% ⚠︎ | 39.62µs | 75.53µs | 20 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.133ms | -27.2% | -26.3% ⚠︎ | 762.59µs | 1.717ms | 20 |

informational; points come from different runners of the same class, so read trends, not single deltas.
