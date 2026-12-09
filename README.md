## aui-perf nightly record

_88 points · 2026-09-03T05:27:14.273Z to 2026-12-09T18:08:16.858Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.14.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 529.67µs | -38.1% | +40.9% ⚠︎ | 441.03µs | 878.77µs | 20 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 805.41µs | -36.0% | +56.1% ⚠︎ | 668.50µs | 1.269ms | 20 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 33.82µs | -41.0% | +42.5% ⚠︎ | 30.40µs | 58.39µs | 20 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 360.34µs | -45.8% | +25.5% ⚠︎ | 352.64µs | 684.93µs | 20 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.561ms | -45.7% | +23.6% ⚠︎ | 5.516ms | 10.600ms | 20 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 150.47µs | -46.7% | +25.5% ⚠︎ | 148.03µs | 289.54µs | 20 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.371ms | -47.5% | +22.4% ⚠︎ | 1.371ms | 2.673ms | 20 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.527ms | -47.0% | +21.9% ⚠︎ | 5.451ms | 10.547ms | 20 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.14µs | -40.1% | +40.5% ⚠︎ | 5.29µs | 10.25µs | 20 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 51.30µs | -38.4% | +37.4% ⚠︎ | 43.62µs | 87.97µs | 20 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 202.96µs | -37.8% | +38.1% ⚠︎ | 172.08µs | 348.01µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 64.45µs | -40.1% | +79.7% ⚠︎ | 49.12µs | 142.03µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 33.83µs | -47.7% | +91.0% ⚠︎ | 25.29µs | 89.11µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 36.78µs | -42.6% | +128.8% ⚠︎ | 26.09µs | 97.66µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 208.30µs | -35.0% | +69.3% ⚠︎ | 151.36µs | 349.05µs | 20 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 48.70µs | -33.8% | +58.0% ⚠︎ | 38.43µs | 76.80µs | 20 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 441.41µs | -35.9% | +45.7% ⚠︎ | 406.32µs | 814.65µs | 20 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.65µs | -35.1% | +74.8% ⚠︎ | 5.10µs | 10.47µs | 20 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 51.59µs | -37.8% | +56.8% ⚠︎ | 43.75µs | 86.75µs | 20 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 421.30µs | -44.2% | +45.5% ⚠︎ | 368.53µs | 779.49µs | 20 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.576ms | -41.3% | +36.1% ⚠︎ | 3.258ms | 6.149ms | 20 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 13.890ms | -42.4% | +33.8% ⚠︎ | 12.946ms | 24.407ms | 20 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.351ms | -42.6% |  | 2.086ms | 4.387ms | 11 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 60.345ms | -40.6% |  | 60.345ms | 110.796ms | 11 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 11.893ms | -36.6% |  | 11.893ms | 20.271ms | 11 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 172.17µs | -52.3% | +12.2% ⚠︎ | 172.17µs | 366.16µs | 20 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 1.603ms | -53.9% | +7.2% | 1.603ms | 3.549ms | 20 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 6.307ms | -54.7% | +6.0% | 6.307ms | 14.192ms | 20 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 200.97µs | -29.4% | +84.2% ⚠︎ | 134.05µs | 292.71µs | 20 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.575ms | -32.1% | +100.4% ⚠︎ | 809.35µs | 2.447ms | 20 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 48.06µs | -32.0% | +79.9% ⚠︎ | 33.02µs | 78.32µs | 20 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 472.78µs | -34.2% | +69.6% ⚠︎ | 340.20µs | 809.66µs | 20 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.597ms | -32.5% | +73.3% ⚠︎ | 1.840ms | 4.194ms | 20 |
| external-message-conversion › core: external message tool results › 100 matches | 60.68µs | -21.0% | +99.0% ⚠︎ | 37.74µs | 92.37µs | 20 |
| external-message-conversion › core: external message tool results › 1000 matches | 610.54µs | -21.8% | +96.9% ⚠︎ | 383.15µs | 928.63µs | 20 |
| external-message-conversion › core: external message tool results › 5000 matches | 3.304ms | -22.7% | +101.0% ⚠︎ | 2.003ms | 4.935ms | 20 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 27.05µs | -33.0% | +68.6% ⚠︎ | 19.93µs | 42.88µs | 20 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 258.85µs | -34.9% | +63.8% ⚠︎ | 191.62µs | 423.12µs | 20 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.377ms | -37.2% | +61.7% ⚠︎ | 1.030ms | 2.231ms | 20 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.17µs | -39.1% | +54.1% ⚠︎ | 0.14µs | 0.29µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.30µs | -38.2% | +54.6% ⚠︎ | 0.24µs | 0.49µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.57µs | -37.7% | +39.7% ⚠︎ | 1.43µs | 2.55µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.39µs | -43.9% | +28.9% ⚠︎ | 0.35µs | 0.70µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.35µs | -33.0% | +70.7% ⚠︎ | 1.64µs | 3.51µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 19.97µs | -34.8% | +65.9% ⚠︎ | 14.52µs | 32.31µs | 20 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 116.14µs | -20.5% | +96.5% ⚠︎ | 89.29µs | 148.42µs | 20 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 660.15µs | -28.0% | +90.3% ⚠︎ | 443.75µs | 916.29µs | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.924ms | -29.4% | +69.8% ⚠︎ | 1.333ms | 2.839ms | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.59µs | -36.4% | +46.5% ⚠︎ | 97.05µs | 208.98µs | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.586ms | -29.8% | +72.6% ⚠︎ | 1.758ms | 3.904ms | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 339.99µs | -31.0% | +61.0% ⚠︎ | 247.12µs | 516.21µs | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 495.91µs | -29.2% | +71.8% ⚠︎ | 349.75µs | 738.31µs | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.836ms | -21.1% | +85.3% ⚠︎ | 3.744ms | 8.120ms | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 469.90µs | -41.3% | +29.9% ⚠︎ | 440.10µs | 941.46µs | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 14.497ms | -39.8% | +72.7% ⚠︎ | 10.436ms | 25.457ms | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.347ms | -39.9% | +61.2% ⚠︎ | 1.738ms | 3.906ms | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.802ms | -35.0% | +73.1% ⚠︎ | 1.348ms | 2.860ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.066ms | -31.5% | +74.2% ⚠︎ | 1.452ms | 3.532ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.230ms | -31.7% | +67.1% ⚠︎ | 1.649ms | 3.813ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.531ms | -35.1% | +49.1% ⚠︎ | 10.834ms | 22.986ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.541ms | -35.2% | +41.8% ⚠︎ | 12.228ms | 24.553ms | 20 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.206ms | -20.2% | +174.1% ⚠︎ | 745.44µs | 1.659ms | 20 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.005ms | -34.0% | +91.0% ⚠︎ | 1.409ms | 3.633ms | 20 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.734ms | -32.5% | +63.6% ⚠︎ | 5.386ms | 11.468ms | 20 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.588ms | +34.0% | +33.4% ⚠︎ | 1.132ms | 1.869ms | 20 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.919ms | +4.2% | +86.7% ⚠︎ | 1.175ms | 2.922ms | 20 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 5.966ms | +40.6% | +114.1% ⚠︎ | 2.839ms | 8.718ms | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 195.56µs | -42.3% | +71.4% ⚠︎ | 181.25µs | 364.98µs | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.684ms | -41.8% | +57.5% ⚠︎ | 1.526ms | 2.948ms | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 186.803ms | -40.9% | +61.4% ⚠︎ | 147.209ms | 315.896ms | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 8.210ms | -40.9% | +53.6% ⚠︎ | 7.597ms | 13.881ms | 20 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.22µs | -48.1% | +21.0% ⚠︎ | 1.19µs | 2.38µs | 20 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.41µs | -49.4% | +12.1% ⚠︎ | 5.41µs | 10.92µs | 20 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 25.93µs | -45.4% | +53.3% ⚠︎ | 17.97µs | 48.41µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.73µs | -21.2% | +27.5% ⚠︎ | 4.54µs | 7.33µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 15.68µs | -35.6% | +30.3% ⚠︎ | 13.52µs | 24.35µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 46.05µs | -20.1% | +26.3% ⚠︎ | 41.11µs | 72.69µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 185.35µs | -46.7% | +34.0% ⚠︎ | 177.17µs | 347.79µs | 20 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.287ms | -34.3% | +131.2% ⚠︎ | 3.559ms | 8.611ms | 20 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 24.384ms | -41.6% | +74.7% ⚠︎ | 23.987ms | 56.308ms | 20 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 293.989ms | -32.4% | +41.4% ⚠︎ | 293.989ms | 561.414ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 378.82µs | -41.0% | +103.6% ⚠︎ | 235.26µs | 739.21µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 612.28µs | -37.0% | +94.3% ⚠︎ | 392.21µs | 1.039ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.070ms | -35.9% | +115.7% ⚠︎ | 1.957ms | 5.904ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 365.77µs | -38.3% | +102.7% ⚠︎ | 254.39µs | 680.76µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.091ms | -28.8% | +104.0% ⚠︎ | 691.39µs | 1.857ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 7.915ms | -48.0% | +65.5% ⚠︎ | 6.974ms | 20.626ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 357.88µs | -39.7% | +115.8% ⚠︎ | 227.25µs | 710.78µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 874.18µs | -31.6% | +138.9% ⚠︎ | 498.33µs | 1.290ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.252ms | -52.2% | +106.7% ⚠︎ | 3.434ms | 15.089ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 153.13µs | -49.2% | +82.0% ⚠︎ | 119.13µs | 355.32µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 374.28µs | -33.3% | +111.5% ⚠︎ | 237.16µs | 661.24µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.468ms | -25.0% | +113.1% ⚠︎ | 1.711ms | 5.662ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 15.11µs | -23.8% | +139.5% ⚠︎ | 8.85µs | 39.43µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 25.77µs | -29.3% | +79.3% ⚠︎ | 18.40µs | 53.83µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 190.80µs | -33.8% | +87.3% ⚠︎ | 135.77µs | 288.07µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 519.41µs | -20.8% | +189.7% ⚠︎ | 271.33µs | 909.49µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 970.25µs | -23.7% | +162.5% ⚠︎ | 490.81µs | 1.337ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 5.930ms | -34.8% | +117.4% ⚠︎ | 3.802ms | 13.244ms | 20 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 153.49µs | -44.2% | +40.9% ⚠︎ | 137.38µs | 274.93µs | 20 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.405ms | -40.1% | +40.1% ⚠︎ | 1.240ms | 2.346ms | 20 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 698.63µs | -41.2% | +37.9% ⚠︎ | 624.63µs | 1.189ms | 20 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 175.77µs | -46.8% | +36.8% ⚠︎ | 168.74µs | 330.48µs | 20 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.519ms | -44.6% | +31.0% ⚠︎ | 1.500ms | 2.744ms | 20 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 780.09µs | -44.4% | +33.2% ⚠︎ | 765.75µs | 1.402ms | 20 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 235.29µs | -31.7% | +60.1% ⚠︎ | 179.59µs | 356.77µs | 20 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 16.466ms | -36.7% | +50.1% ⚠︎ | 13.578ms | 28.310ms | 20 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 628.161ms | -22.2% | +113.3% ⚠︎ | 382.869ms | 810.218ms | 20 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 130.66µs | -45.9% | +32.7% ⚠︎ | 128.43µs | 243.98µs | 20 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.068ms | -43.9% | +26.3% ⚠︎ | 1.048ms | 1.911ms | 20 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 543.12µs | -44.7% | +25.9% ⚠︎ | 537.61µs | 981.25µs | 20 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 140.94µs | -30.8% |  | 98.43µs | 215.84µs | 20 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 672.58µs | -27.7% |  | 457.68µs | 1.006ms | 20 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 156.18µs | -31.1% |  | 108.43µs | 237.00µs | 20 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 724.94µs | -27.5% |  | 481.00µs | 1.038ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.220ms | -41.7% | +47.1% ⚠︎ | 1.925ms | 4.032ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.188ms | -43.7% | +44.2% ⚠︎ | 1.934ms | 3.883ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.156ms | -43.0% | +47.3% ⚠︎ | 1.818ms | 3.908ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.159ms | -42.6% | +57.8% ⚠︎ | 1.844ms | 4.087ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.392ms | -43.1% | +60.7% ⚠︎ | 1.145ms | 2.503ms | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.089ms | -40.1% | +49.8% ⚠︎ | 1.809ms | 3.535ms | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.066ms | -40.5% | +49.5% ⚠︎ | 1.705ms | 3.549ms | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 225.32µs | -27.0% | +98.5% ⚠︎ | 145.08µs | 308.72µs | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 92.97µs | -23.5% | +44.9% ⚠︎ | 78.05µs | 153.96µs | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.109ms | -40.2% | +50.6% ⚠︎ | 921.60µs | 1.901ms | 20 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.224ms | -41.6% | +61.8% ⚠︎ | 932.57µs | 2.155ms | 20 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.313ms | -39.8% | +71.9% ⚠︎ | 984.54µs | 2.307ms | 20 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 29.99µs | -37.7% | +38.1% ⚠︎ | 27.07µs | 55.97µs | 20 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 31.70µs | -37.4% | +42.1% ⚠︎ | 28.81µs | 56.01µs | 20 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 46.05µs | -39.0% | +40.5% ⚠︎ | 39.62µs | 75.53µs | 20 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 951.00µs | -38.9% | +49.7% ⚠︎ | 762.59µs | 1.717ms | 20 |

informational; points come from different runners of the same class, so read trends, not single deltas.
