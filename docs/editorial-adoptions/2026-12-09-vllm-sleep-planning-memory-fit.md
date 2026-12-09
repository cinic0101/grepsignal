# December 9 editorial adoption: memory fit in shared-GPU training

The GrepSignal owner approved this exact Signal for public draft preparation at 2026-12-09T01:10:33.832276Z. Approval covers the reviewed vLLM memory-fit Signal only, not merging, deployment or adoption of other material.

The [vLLM engineering report](https://vllm.ai/blog/2026-12-07-sleep-whole-gpu) records a patched DeepSeek rollout setup and a separate 46B trainer measurement. The trainer's main throughput gain came when two examples could fit at once, before the checkpoint lowered idle GPU memory to near zero. That is a measured fit threshold and per-GPU trainer rate, not a measurement of full-cycle training throughput or evidence of a stock release. This is one authored report, not independent replication.

The exact private proposal passed independent editorial review at 2026-12-09T01:02:15.056Z. Its original evidence ceiling of 2026-12-10T00:59:51.684Z did not change on rechecking the source. No third-party article content, image, code or reuse right is carried forward. This receipt does not attest first publication, a change to any Thread or forecast, or deployment.
