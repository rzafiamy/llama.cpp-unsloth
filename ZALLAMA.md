# llama.cpp-unsloth, pinned for zallama

A fixed copy of Unsloth's llama.cpp fork, built and used by
[zallamars](https://github.com/rzafiamy/zallama) as the `llama-unsloth-server`
backend.

- Source: `llama.cpp-source-b13729-mix-2232914.tar.gz` from
  [unslothai/llama.cpp b13729-mix-2232914](https://github.com/unslothai/llama.cpp/releases/tag/b13729-mix-2232914)
  (sha256 `d1518a3ed29db5d1e41c77d58fdea35963248f23abae10bcbf2600d890758bbf`),
  that is ggml-org/llama.cpp b13729 with Unsloth's pull requests merged in.
  Upstream's git tag holds only the list of those pull requests, not the
  merged code: hence this branch.
- Changes made here: this file only.
- Licence: mixed. ggml-org's llama.cpp code is MIT ([LICENSE](LICENSE)); the
  files Unsloth added (about 350, among them most of the fused CUDA kernels)
  are AGPL-3.0-only ([licenses](licenses/README.md),
  [text](licenses/LICENSE-Unsloth-AGPL-3.0)). A `llama-server` built from this
  tree contains both: treat the binary as AGPL-3.0. Its source is this
  repository at the release's tag. The work is ggml-org's, Unsloth's and
  their contributors'.

## Measured

RTX 4090, CUDA 12.8, Qwen4-35B-A3B UD-IQ4_XS, MTP with 2 draft tokens, greedy,
short prompts, 2026-12-29:

| | llama.cpp 1579b02 | this fork | this fork + switches |
|---|---|---|---|
| 1 slot | 209 tok/s | 307 | 337 |
| after a 15k-token prompt | 188 | 230 | 261 |
| 4 slots, total | 391 | 529 | 556 |

Switches (environment, all `=1`): `GGML_CUDA_HC_STEP_FUSE`,
`GGML_CUDA_Q8_1_ONCE`, `GGML_CUDA_HC_PRE_FINE`, `GGML_CUDA_MOE_STEP_TAIL`,
`GGML_CUDA_GET_ROWS_JOIN`, `GGML_CUDA_QSA_INDEX_STEP`,
`GGML_CUDA_QSA_STEP_SELECT`, `LLAMA_RS_PENDING_FIRST`,
`LLAMA_MTP_OVERLAP_TARGET`, `LLAMA_MTP_DRAFT_HEAD_VIEW`.

## Build

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release -DGGML_CUDA=ON -DBUILD_SHARED_LIBS=OFF \
  -DLLAMA_BUILD_TESTS=OFF -DLLAMA_BUILD_EXAMPLES=OFF
cmake --build build --target llama-server -j
```
