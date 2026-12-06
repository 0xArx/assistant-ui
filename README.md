## aui-perf nightly record

_85 points · 2026-09-03T05:27:14.273Z to 2026-12-06T13:46:42.635Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.14.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 555.46µs | -35.1% | +44.3% ⚠︎ | 371.34µs | 878.77µs | 20 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 849.98µs | -32.5% | +63.4% ⚠︎ | 516.00µs | 1.269ms | 20 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 34.58µs | -39.7% | +46.5% ⚠︎ | 23.73µs | 58.39µs | 20 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 364.44µs | -45.2% | +28.4% ⚠︎ | 287.24µs | 684.93µs | 20 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.659ms | -44.8% | +28.0% ⚠︎ | 4.498ms | 10.600ms | 20 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 156.03µs | -44.7% | +31.6% ⚠︎ | 119.90µs | 289.54µs | 20 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.402ms | -46.2% | +27.2% ⚠︎ | 1.120ms | 2.673ms | 20 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.714ms | -45.2% | +30.6% ⚠︎ | 4.535ms | 10.547ms | 20 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.59µs | -35.7% | +48.7% ⚠︎ | 4.36µs | 10.25µs | 20 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 55.27µs | -33.7% | +46.3% ⚠︎ | 36.02µs | 87.97µs | 20 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 214.22µs | -34.3% | +44.3% ⚠︎ | 141.91µs | 348.01µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 63.41µs | -41.0% | +71.1% ⚠︎ | 35.87µs | 142.03µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 34.06µs | -47.3% | +90.1% ⚠︎ | 17.71µs | 89.11µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 36.35µs | -43.3% | +110.7% ⚠︎ | 16.08µs | 97.66µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 212.61µs | -33.7% | +68.5% ⚠︎ | 123.04µs | 349.05µs | 20 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 52.33µs | -28.8% | +67.2% ⚠︎ | 30.82µs | 76.80µs | 20 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 448.23µs | -34.9% | +44.5% ⚠︎ | 302.91µs | 814.65µs | 20 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.93µs | -32.4% | +77.4% ⚠︎ | 3.81µs | 10.47µs | 20 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 54.87µs | -33.8% | +63.2% ⚠︎ | 32.90µs | 86.75µs | 20 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 432.84µs | -42.7% | +41.3% ⚠︎ | 285.79µs | 779.49µs | 20 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.610ms | -40.7% | +29.8% ⚠︎ | 2.554ms | 6.149ms | 20 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.066ms | -41.7% | +23.5% ⚠︎ | 9.985ms | 24.407ms | 20 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.697ms | -34.2% |  | 2.086ms | 4.387ms | 8 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 66.202ms | -34.9% |  | 62.415ms | 110.796ms | 8 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 12.706ms | -32.2% |  | 12.031ms | 20.271ms | 8 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 173.49µs | -51.9% | +10.3% ⚠︎ | 141.46µs | 366.16µs | 20 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 1.633ms | -53.0% | +4.3% | 1.346ms | 3.549ms | 20 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 6.424ms | -53.9% | +0.8% | 5.326ms | 14.192ms | 20 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 216.68µs | -23.9% | +95.8% ⚠︎ | 106.15µs | 292.71µs | 20 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.500ms | -35.3% | +75.5% ⚠︎ | 786.03µs | 2.447ms | 20 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 49.03µs | -30.6% | +81.2% ⚠︎ | 26.72µs | 78.32µs | 20 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 490.60µs | -31.7% | +71.9% ⚠︎ | 278.76µs | 809.66µs | 20 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.658ms | -30.9% | +75.0% ⚠︎ | 1.498ms | 4.194ms | 20 |
| external-message-conversion › core: external message tool results › 100 matches | 63.06µs | -17.9% | +95.4% ⚠︎ | 30.49µs | 92.37µs | 20 |
| external-message-conversion › core: external message tool results › 1000 matches | 645.71µs | -17.2% | +99.5% ⚠︎ | 310.12µs | 928.63µs | 20 |
| external-message-conversion › core: external message tool results › 5000 matches | 3.536ms | -17.3% | +109.1% ⚠︎ | 1.644ms | 4.935ms | 20 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 27.90µs | -30.9% | +63.2% ⚠︎ | 16.04µs | 42.88µs | 20 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 266.77µs | -32.9% | +59.6% ⚠︎ | 158.01µs | 423.12µs | 20 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.450ms | -33.9% | +59.9% ⚠︎ | 851.76µs | 2.231ms | 20 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.18µs | -37.6% | +55.4% ⚠︎ | 0.11µs | 0.29µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.31µs | -37.4% | +54.4% ⚠︎ | 0.20µs | 0.49µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.59µs | -36.8% | +36.0% ⚠︎ | 1.09µs | 2.55µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.40µs | -43.2% | +32.1% ⚠︎ | 0.27µs | 0.70µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.36µs | -32.8% | +69.3% ⚠︎ | 1.38µs | 3.51µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 20.23µs | -34.0% | +65.2% ⚠︎ | 12.04µs | 32.31µs | 20 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 116.15µs | -20.5% | +87.4% ⚠︎ | 59.12µs | 148.42µs | 20 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 662.25µs | -27.7% | +88.7% ⚠︎ | 346.91µs | 916.29µs | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.975ms | -27.6% | +71.2% ⚠︎ | 1.133ms | 2.839ms | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.65µs | -36.3% | +45.3% ⚠︎ | 79.58µs | 208.98µs | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.593ms | -29.6% | +70.3% ⚠︎ | 1.498ms | 3.904ms | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 352.41µs | -28.5% | +64.0% ⚠︎ | 211.20µs | 516.21µs | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 522.30µs | -25.4% | +74.1% ⚠︎ | 288.59µs | 738.31µs | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.218ms | -29.4% | +61.6% ⚠︎ | 3.149ms | 8.120ms | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 484.99µs | -39.4% | +33.1% ⚠︎ | 319.48µs | 941.46µs | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 15.017ms | -37.7% | +73.0% ⚠︎ | 8.393ms | 25.457ms | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.428ms | -37.9% | +64.0% ⚠︎ | 1.456ms | 3.906ms | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.804ms | -35.0% | +67.1% ⚠︎ | 1.041ms | 2.860ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.074ms | -31.2% | +71.2% ⚠︎ | 1.186ms | 3.532ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.267ms | -30.6% | +65.8% ⚠︎ | 1.335ms | 3.813ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.542ms | -35.1% | +47.7% ⚠︎ | 9.073ms | 22.986ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.708ms | -34.4% | +41.3% ⚠︎ | 10.256ms | 24.553ms | 20 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.217ms | -19.5% | +158.2% ⚠︎ | 440.23µs | 1.659ms | 20 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.060ms | -32.2% | +91.9% ⚠︎ | 1.050ms | 3.633ms | 20 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.853ms | -31.3% | +63.8% ⚠︎ | 4.115ms | 11.468ms | 20 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.535ms | +29.4% | +35.8% ⚠︎ | 1.109ms | 1.869ms | 20 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 2.005ms | +8.9% | +94.0% ⚠︎ | 1.027ms | 2.922ms | 20 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 6.027ms | +42.0% | +132.5% ⚠︎ | 2.787ms | 8.718ms | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 209.43µs | -38.2% | +81.4% ⚠︎ | 114.09µs | 364.98µs | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.812ms | -37.4% | +67.4% ⚠︎ | 1.069ms | 2.948ms | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 191.502ms | -39.4% | +62.6% ⚠︎ | 115.765ms | 315.896ms | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 8.580ms | -38.2% | +60.5% ⚠︎ | 5.344ms | 13.881ms | 20 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.32µs | -43.9% | +28.9% ⚠︎ | 1.00µs | 2.38µs | 20 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.80µs | -45.7% | +17.8% ⚠︎ | 4.82µs | 10.92µs | 20 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 27.26µs | -42.6% | +55.4% ⚠︎ | 16.92µs | 48.41µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.69µs | -21.9% | +22.8% ⚠︎ | 3.08µs | 7.33µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 15.95µs | -34.5% | +19.3% ⚠︎ | 12.03µs | 24.35µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.72µs | -20.7% | +24.0% ⚠︎ | 30.35µs | 72.69µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 178.65µs | -48.6% | +23.7% ⚠︎ | 138.29µs | 347.79µs | 20 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.638ms | -28.9% | +132.5% ⚠︎ | 1.854ms | 8.611ms | 20 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 26.666ms | -36.2% | +88.8% ⚠︎ | 13.949ms | 56.308ms | 20 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 343.501ms | -21.1% | +48.7% ⚠︎ | 182.087ms | 561.414ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 373.92µs | -41.8% | +101.1% ⚠︎ | 186.07µs | 739.21µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 635.13µs | -34.6% | +92.0% ⚠︎ | 315.10µs | 1.039ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.172ms | -33.7% | +114.2% ⚠︎ | 1.423ms | 5.904ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 346.08µs | -41.7% | +77.0% ⚠︎ | 180.48µs | 680.76µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.206ms | -21.3% | +123.1% ⚠︎ | 534.65µs | 1.857ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 8.874ms | -41.7% | +55.6% ⚠︎ | 4.782ms | 20.626ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 375.24µs | -36.8% | +100.6% ⚠︎ | 165.84µs | 710.78µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 955.21µs | -25.2% | +141.7% ⚠︎ | 365.89µs | 1.290ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.785ms | -47.3% | +118.9% ⚠︎ | 2.541ms | 15.089ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 153.85µs | -49.0% | +57.7% ⚠︎ | 84.15µs | 355.32µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 376.67µs | -32.9% | +98.0% ⚠︎ | 176.94µs | 661.24µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.420ms | -26.4% | +81.8% ⚠︎ | 1.158ms | 5.662ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 15.94µs | -19.6% | +149.2% ⚠︎ | 6.31µs | 39.43µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 26.85µs | -26.4% | +79.8% ⚠︎ | 14.38µs | 53.83µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 202.89µs | -29.6% | +84.7% ⚠︎ | 101.89µs | 288.07µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 494.26µs | -24.6% | +187.3% ⚠︎ | 179.29µs | 909.49µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 920.87µs | -27.5% | +132.8% ⚠︎ | 369.62µs | 1.337ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 6.103ms | -32.9% | +91.4% ⚠︎ | 2.728ms | 13.244ms | 20 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 160.29µs | -41.7% | +43.3% ⚠︎ | 108.91µs | 274.93µs | 20 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.450ms | -38.1% | +45.1% ⚠︎ | 1.002ms | 2.346ms | 20 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 725.17µs | -39.0% | +43.9% ⚠︎ | 506.55µs | 1.189ms | 20 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 183.53µs | -44.5% | +36.9% ⚠︎ | 125.86µs | 330.48µs | 20 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.591ms | -42.0% | +38.6% ⚠︎ | 1.157ms | 2.744ms | 20 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 807.65µs | -42.4% | +33.8% ⚠︎ | 583.09µs | 1.402ms | 20 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 238.03µs | -30.9% | +60.5% ⚠︎ | 146.98µs | 356.77µs | 20 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 17.298ms | -33.5% | +58.2% ⚠︎ | 10.972ms | 28.310ms | 20 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 666.258ms | -17.5% | +123.5% ⚠︎ | 294.483ms | 810.218ms | 20 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 135.44µs | -43.9% | +30.8% ⚠︎ | 93.28µs | 243.98µs | 20 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.071ms | -43.7% | +22.6% ⚠︎ | 786.61µs | 1.911ms | 20 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 558.18µs | -43.1% | +25.5% ⚠︎ | 391.90µs | 981.25µs | 20 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 157.96µs | -22.4% |  | 98.43µs | 215.84µs | 17 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 733.46µs | -21.1% |  | 457.68µs | 1.006ms | 17 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 177.97µs | -21.5% |  | 108.43µs | 237.00µs | 17 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 796.38µs | -20.4% |  | 481.00µs | 1.038ms | 17 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.281ms | -40.0% | +34.8% ⚠︎ | 1.509ms | 4.032ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.254ms | -42.0% | +36.9% ⚠︎ | 1.517ms | 3.883ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.272ms | -40.0% | +39.9% ⚠︎ | 1.464ms | 3.908ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.196ms | -41.6% | +47.4% ⚠︎ | 1.368ms | 4.087ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.440ms | -41.1% | +49.0% ⚠︎ | 866.42µs | 2.503ms | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.170ms | -37.8% | +48.0% ⚠︎ | 1.394ms | 3.535ms | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.142ms | -38.3% | +45.9% ⚠︎ | 1.382ms | 3.549ms | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 206.57µs | -33.1% | +80.9% ⚠︎ | 113.51µs | 308.72µs | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 94.57µs | -22.2% | +45.9% ⚠︎ | 64.09µs | 153.96µs | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.157ms | -37.6% | +46.4% ⚠︎ | 736.21µs | 1.901ms | 20 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.312ms | -37.4% | +66.2% ⚠︎ | 756.24µs | 2.155ms | 20 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.345ms | -38.3% | +72.5% ⚠︎ | 763.62µs | 2.307ms | 20 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 31.09µs | -35.4% | +42.0% ⚠︎ | 21.24µs | 55.97µs | 20 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 33.30µs | -34.3% | +48.6% ⚠︎ | 21.99µs | 56.01µs | 20 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 54.27µs | -28.1% | +68.4% ⚠︎ | 32.78µs | 75.53µs | 20 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 967.46µs | -37.8% | +50.4% ⚠︎ | 635.40µs | 1.717ms | 20 |

informational; points come from different runners of the same class, so read trends, not single deltas.
