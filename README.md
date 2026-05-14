# Prog-It

User speaks → STT → Claude streams tokens
                          │
                          ├─ token SSE event  → frontend updates chat UI
                          │
                          └─ _az_req.input_stream.write(token)
                                    │
                              Azure WebSocket v2
                                    │
                              synthesizing event (background thread)
                                    │
                              _az_audio_q.put(chunk)
                                    │
                          drained between tokens
                                    │
                          audio SSE event (base64)
                                    │
                          frontend MediaSource.appendBuffer()
                                    │
                          Audio element plays in real-time ◄────────────
                                                                        │
Claude finishes → input_stream.close() → _az_future.get()             │
               → drain remaining queue                                  │
               → audio_done SSE event → ms.endOfStream() ─────────────┘
               → done / formatted / pdf_refs events
