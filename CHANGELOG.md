# Changelog

Newest first. Every entry is a change in the public `openai/codex` source.

## 2026-12-24 07:15 UTC · [`openai/codex@c38deaad7415`](https://github.com/openai/codex/commit/c38deaad741577294d6fc4769532ec6c3d07dc79)

**Feature flags**
- added `truthful_environment_status` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#70444](https://github.com/openai/codex/pull/70444) Report environment readiness on demand behind a feature flag (#70444) (2026-12-24 02:18 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/254fb6369c0e...c38deaad7415)

## 2026-12-23 06:59 UTC · [`openai/codex@254fb6369c0e`](https://github.com/openai/codex/commit/254fb6369c0ee81c68cdcf0c996116e7156410a4)

**Feature flags**
- added `backend_first_thread_delete` (UnderDevelopment, off by default)
- added `proactive_audio_history_trimming` (Stable, on by default)

**Commits that touched these files**
- [#70200](https://github.com/openai/codex/pull/70200) Make proactive audio history trimming configurable (#70200) (2026-12-23 01:44 UTC)
- [#70230](https://github.com/openai/codex/pull/70230) Gate local thread deletion on optional backend acknowledgment (#70230) (2026-12-23 04:07 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/506b622602bf...254fb6369c0e)

## 2026-12-22 20:45 UTC · [`openai/codex@506b622602bf`](https://github.com/openai/codex/commit/506b622602bfd57f336fee112ba7b19a253779b1)

**Feature flags**
- added `apps_resource_links` (UnderDevelopment, off by default)
- added `truncate_mcp_arguments` (Stable, on by default)

**Commits that touched these files**
- [#70158](https://github.com/openai/codex/pull/70158) Allow opting out of MCP argument truncation in paginated history (#70158) (2026-12-22 19:18 UTC)
- [#70172](https://github.com/openai/codex/pull/70172) Read MCP resource links using the app account that returned them (#70172) (2026-12-22 20:25 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/cce7d4e9dfea...506b622602bf)

## 2026-12-22 06:57 UTC · [`openai/codex@cce7d4e9dfea`](https://github.com/openai/codex/commit/cce7d4e9dfea1ab6d6b0c0e4edfda98fd0ad3be8)

**Feature flags**
- added `file_image_token_accounting` (UnderDevelopment, off by default)
- added `image_generation_minimal_rewrite` (UnderDevelopment, off by default)
- added `image_generation_prompt_guidance` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#69975](https://github.com/openai/codex/pull/69975) Use prepared image dimensions to estimate tokens for compaction (#69975) (2026-12-22 01:57 UTC)
- [#70006](https://github.com/openai/codex/pull/70006) Add opt-in prompt guidance for deferred ImageGen calls (#70006) (2026-12-22 06:05 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/d38f09a9b8be...cce7d4e9dfea)

## 2026-12-22 00:19 UTC · [`openai/codex@d38f09a9b8be`](https://github.com/openai/codex/commit/d38f09a9b8be3c8378c5e97677185d1e212d555e)

**Feature flags**
- added `executor_plugin_reconciliation` (UnderDevelopment, off by default)

**chatgpt.com / openai.com URLs**
- added `https://chatgpt.com/backend-api/codex-voice/live`

**Commits that touched these files**
- [#69937](https://github.com/openai/codex/pull/69937) Add opt-in cloud plugin reconciliation to executor discovery (#69937) (2026-12-21 21:38 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/0519eb6b0480...d38f09a9b8be)

## 2026-12-20 08:25 UTC · [`openai/codex@0519eb6b0480`](https://github.com/openai/codex/commit/0519eb6b04800c9cecbb94c262f9bb3e9b0c9b51)

**Feature flags**
- added `additional_context_getter` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#69530](https://github.com/openai/codex/pull/69530) Let models fetch deferred context by key during a turn (#69530) (2026-12-20 04:46 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/f5a2ea15a858...0519eb6b0480)

## 2026-12-18 21:48 UTC · [`openai/codex@f5a2ea15a858`](https://github.com/openai/codex/commit/f5a2ea15a858a37d3c31a9430cebd580b4164969)

**Feature flags**
- added `direct_tool_namespace_updates` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#69224](https://github.com/openai/codex/pull/69224) Allow unchanged direct tool namespaces to return by name (#69224) (2026-12-18 20:29 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/dee711f17f09...f5a2ea15a858)

## 2026-12-18 00:39 UTC · [`openai/codex@dee711f17f09`](https://github.com/openai/codex/commit/dee711f17f094608242ff2501d34829f2d9dfcb8)

**Feature flags**
- changed `analytics_plan_history` default_enabled: False → True; description: "Preview five-hour and weekly allowance history for consumer accounts in /analytics." → None; name: "Analytics plan history" → None; stage: "Experimental" → "Removed"

**Commits that touched these files**
- [#68950](https://github.com/openai/codex/pull/68950) Always show plan history for consumer accounts in `/analytics` (#68950) (2026-12-17 21:18 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/798d8a3b69f3...dee711f17f09)

## 2026-12-17 03:19 UTC · [`openai/codex@798d8a3b69f3`](https://github.com/openai/codex/commit/798d8a3b69f322a65c8ec2481338b15d265ef325)

**Feature flags**
- added `rollout_image_blobs` (UnderDevelopment, off by default)
- removed `incremental_tools_legacy_gcp`

**Commits that touched these files**
- [#68695](https://github.com/openai/codex/pull/68695) Support persistent Guardian v3 shadow reviews (#68695) (2026-12-17 00:34 UTC)
- [#68704](https://github.com/openai/codex/pull/68704) Add opt-in image blob storage for local rollouts (#68704) (2026-12-17 01:16 UTC)
- [#68714](https://github.com/openai/codex/pull/68714) Use `incremental_tools` for regular GCP Responses (#68714) (2026-12-17 01:26 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/8e1f4d334a17...798d8a3b69f3)

## 2026-12-16 23:13 UTC · [`openai/codex@8e1f4d334a17`](https://github.com/openai/codex/commit/8e1f4d334a17ca609e725066db4340bf8f5e1a31)

**Feature flags**
- changed `incremental_exec_tools` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"
- changed `statsig_gates` default_enabled: False → None; stage: "UnderDevelopment" → "Stable"

**Commits that touched these files**
- [#68656](https://github.com/openai/codex/pull/68656) Enable Statsig gates by default in builds with a bundled client key (#68656) (2026-12-16 21:24 UTC)
- [#68665](https://github.com/openai/codex/pull/68665) Enable `incremental_exec_tools` by default (#68665) (2026-12-16 22:06 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/cfbce2dbd83f...8e1f4d334a17)

## 2026-12-16 05:15 UTC · [`openai/codex@cfbce2dbd83f`](https://github.com/openai/codex/commit/cfbce2dbd83ffeed167bb5ae5f7d4bb9c5a446bd)

**Feature flags**
- added `mcp_direct_call_mixed_output` (UnderDevelopment, off by default)
- changed `external_agent_memory_import` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"

**Commits that touched these files**
- [#68286](https://github.com/openai/codex/pull/68286) Enable external agent memory import by default (#68286) (2026-12-15 17:48 UTC)
- [#68392](https://github.com/openai/codex/pull/68392) Add opt-in support for mixed output from direct MCP tool calls (#68392) (2026-12-16 02:47 UTC)
- [#68404](https://github.com/openai/codex/pull/68404) Separate host permissions from feature release stages (#68404) (2026-12-16 03:20 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/74d685f14c11...cfbce2dbd83f)

## 2026-12-15 11:38 UTC · [`openai/codex@74d685f14c11`](https://github.com/openai/codex/commit/74d685f14c11ba00b6e2b53e727348cf23be168d)

**Feature flags**
- changed `defer_environment_context` stage: "UnderDevelopment" → "Removed"
- changed `tui_multi_backend` default_enabled: False → True; description: "Restart locally. /agents shows Cloud if available." → None; name: "Local and Cloud tasks" → None; stage: "Experimental" → "Stable"

**Commits that touched these files**
- [#67990](https://github.com/openai/codex/pull/67990) Enable TUI multi-backend support by default without delaying startup (#67990) (2026-12-14 18:35 UTC)
- [#68048](https://github.com/openai/codex/pull/68048) Control environment context deferral per model (#68048) (2026-12-14 23:42 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/2c8b08b2f005...74d685f14c11)

## 2026-12-12 04:34 UTC · [`openai/codex@2c8b08b2f005`](https://github.com/openai/codex/commit/2c8b08b2f00536508cef8f4cc494e56ca9ac7f33)

**Models in the bundled catalog**
- added `gpt-6.3-astra` ("GPT-6.3-Astra", visibility list, context_window 272000)
- changed `gpt-5.5` priority: 13 → 14
- changed `gpt-5.6-luna` priority: 10 → 11
- changed `gpt-5.6-sol` priority: 8 → 9
- changed `gpt-5.6-terra` priority: 9 → 10
- changed `gpt-6-astra` priority: 5 → 6
- changed `gpt-6-luna` priority: 7 → 8
- changed `gpt-6-sol` priority: 6 → 7
- changed `gpt-6.1-sol` priority: 4 → 5
- changed `gpt-6.1-terra` priority: 3 → 4
- changed `gpt-6.2-astra` description: "Our most capable model for complex coding and professional work." → "Previous generation model for complex coding and professional work."; priority: 2 → 3
- changed `gpt-6.2-sol` priority: 1 → 2
- changed `gpt-daybreak-blue-latest` priority: 11 → 12
- changed `gpt-daybreak-red-latest` priority: 12 → 13

**Commits that touched these files**
- [#67276](https://github.com/openai/codex/pull/67276) Add GPT-6.3 Astra to the Codex model catalogs (#67276) (2026-12-11 19:21 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/114057a7ca29...2c8b08b2f005)

## 2026-12-11 11:44 UTC · [`openai/codex@114057a7ca29`](https://github.com/openai/codex/commit/114057a7ca29f3681e617087c4952d063706b546)

**Feature flags**
- added `chatgpt_account_switching` (UnderDevelopment, off by default)

**Model IDs anywhere in source**
- changed `gpt-reserve`: "codex-rs/protocol/src/error.rs" → "codex-rs/app-server-client/src/cloud_backend/model_defaults.rs"

**Commits that touched these files**
- [#67029](https://github.com/openai/codex/pull/67029) Add support for saving a second ChatGPT login (#67029) (2026-12-11 03:06 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/a3e2dc16a7cb...114057a7ca29)

## 2026-12-10 22:25 UTC · [`openai/codex@a3e2dc16a7cb`](https://github.com/openai/codex/commit/a3e2dc16a7cbb20f7db34d496044d6a4a93d38ae)

**Feature flags**
- added `host_skills_read` (UnderDevelopment, off by default)
- added `pathless_host_skills` (UnderDevelopment, off by default)
- added `prefer_search_mcp` (UnderDevelopment, off by default)
- changed `tui_multi_backend` description: "Restart a local macOS or Linux TUI for /agents." → "Restart locally. /agents shows Cloud if available."

**Commits that touched these files**
- [#66867](https://github.com/openai/codex/pull/66867) Enable the experimental Cloud backend in the Windows TUI (#66867) (2026-12-10 13:20 UTC)
- [#66907](https://github.com/openai/codex/pull/66907) Add an opt-in Search MCP preference for local CLI threads (#66907) (2026-12-10 18:01 UTC)
- [#66936](https://github.com/openai/codex/pull/66936) Let skills.read open host skills by name (#66936) (2026-12-10 20:33 UTC)
- [#66966](https://github.com/openai/codex/pull/66966) List host skills by name when `skills.read` is available (#66966) (2026-12-10 22:14 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/0f2f1d2c848b...a3e2dc16a7cb)

## 2026-12-10 05:58 UTC · [`openai/codex@0f2f1d2c848b`](https://github.com/openai/codex/commit/0f2f1d2c848b00d98373915bbeed986f4df56438)

**Feature flags**
- added `reuse_executor_config_for_mcp` (UnderDevelopment, off by default)
- changed `tui_extensions_statusline` default_enabled: False → True; description: "Restart the TUI, then use /statusline." → None; name: "Custom status line" → None; stage: "Experimental" → "Stable"

**Commits that touched these files**
- [#66693](https://github.com/openai/codex/pull/66693) Use a base WebSocket warm-up on cold resume (#66693) (2026-12-09 18:30 UTC)
- [#66750](https://github.com/openai/codex/pull/66750) Reuse executor config reads for HTTP MCP discovery (#66750) (2026-12-10 01:37 UTC)
- [#66774](https://github.com/openai/codex/pull/66774) Enable custom MCP status line providers by default (#66774) (2026-12-10 03:30 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/d74f993b3b4b...0f2f1d2c848b)

## 2026-12-09 15:34 UTC · [`openai/codex@d74f993b3b4b`](https://github.com/openai/codex/commit/d74f993b3b4b8f1b0d42063142dc038c83f0817d)

**Feature flags**
- added `defer_current_time_tool` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#66580](https://github.com/openai/codex/pull/66580) Defer current-time tool discovery in Code Mode (#66580) (2026-12-09 07:21 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/4c4f82e5fbd9...d74f993b3b4b)

## 2026-12-09 02:40 UTC · [`openai/codex@4c4f82e5fbd9`](https://github.com/openai/codex/commit/4c4f82e5fbd9fbbfa310010b9ac8c4871b58b258)

**Feature flags**
- added `guardian_audio_transcription` (UnderDevelopment, off by default)
- changed `hide_model_catalog_in_context` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"
- changed `model_catalog_in_context` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"
- changed `model_catalog_lookup` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"

**Commits that touched these files**
- [#66478](https://github.com/openai/codex/pull/66478) Enable on-demand subagent model lookup by default (#66478) (2026-12-08 19:58 UTC)
- [#66512](https://github.com/openai/codex/pull/66512) Capture inline audio transcripts for Guardian approvals (#66512) (2026-12-08 23:52 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/a35a6bc9e40c...4c4f82e5fbd9)

## 2026-12-08 17:03 UTC · [`openai/codex@a35a6bc9e40c`](https://github.com/openai/codex/commit/a35a6bc9e40ca544b243e62d4475dd6815de9f6f)

**Plan types**
- added `FinServ`
- added `HcConsumption`
- added `Law`

**Commits that touched these files**
- [#66340](https://github.com/openai/codex/pull/66340) Support Enterprise consumption plans in Codex (#66340) (2026-12-08 07:38 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/a288a05db820...a35a6bc9e40c)

## 2026-12-08 05:20 UTC · [`openai/codex@a288a05db820`](https://github.com/openai/codex/commit/a288a05db820a4e4fa414141f69f8c1a3902d6b4)

**Feature flags**
- added `tui_dots` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#66228](https://github.com/openai/codex/pull/66228) Add Dot conversations to the Codex TUI (#66228) (2026-12-07 19:22 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/0deacb508368...a288a05db820)

## 2026-12-07 16:24 UTC · [`openai/codex@0deacb508368`](https://github.com/openai/codex/commit/0deacb508368cda939eb57713c8fc55efec7ff6a)

**Feature flags**
- added `defer_async_user_messaging` (Stable, on by default)
- added `hide_model_catalog_in_context` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#66151](https://github.com/openai/codex/pull/66151) Defer async user messaging tools until discovered (#66151) (2026-12-07 08:50 UTC)
- [#66170](https://github.com/openai/codex/pull/66170) Add a feature flag to hide the spawn model catalog from context (#66170) (2026-12-07 11:29 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/837831438b6a...0deacb508368)

## 2026-12-07 04:40 UTC · [`openai/codex@837831438b6a`](https://github.com/openai/codex/commit/837831438b6a20f8ac25bdc0d490d9b2d7fc6766)

**Feature flags**
- changed `tui_multi_backend` description: None → "Restart a local macOS or Linux TUI for /agents."; name: None → "Local and Cloud tasks"; stage: "UnderDevelopment" → "Experimental"

**Commits that touched these files**
- [#66091](https://github.com/openai/codex/pull/66091) Expose local and Cloud tasks in the TUI experimental menu (#66091) (2026-12-07 01:33 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/ba6b1388d764...837831438b6a)

## 2026-12-06 23:34 UTC · [`openai/codex@ba6b1388d764`](https://github.com/openai/codex/commit/ba6b1388d76499e7b6e45fd86ac5e6904bdc27a9)

**Feature flags**
- added `model_catalog_lookup` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#66068](https://github.com/openai/codex/pull/66068) Add on-demand lookup for subagent model choices (#66068) (2026-12-06 21:34 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/ae5fc446f809...ba6b1388d764)

## 2026-12-06 00:37 UTC · [`openai/codex@ae5fc446f809`](https://github.com/openai/codex/commit/ae5fc446f809fca463a3dad1eb4981f42117474f)

**Feature flags**
- added `defer_environment_context` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#65950](https://github.com/openai/codex/pull/65950) Defer environment details to an on-demand lookup (#65950) (2026-12-05 23:11 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/a4f5ee362b77...ae5fc446f809)

## 2026-12-05 18:43 UTC · [`openai/codex@a4f5ee362b77`](https://github.com/openai/codex/commit/a4f5ee362b77f5d11d0ddd4a82d408f2d8fe08dc)

**Feature flags**
- added `config_tools` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#65895](https://github.com/openai/codex/pull/65895) Expose live turn settings in Code Mode and fix V2 slot accounting (#65895) (2026-12-05 14:38 UTC)
- [#65897](https://github.com/openai/codex/pull/65897) Let users adjust subagent concurrency for the current session (#65897) (2026-12-05 14:52 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/30a9e69edd5c...a4f5ee362b77)

## 2026-12-05 01:41 UTC · [`openai/codex@30a9e69edd5c`](https://github.com/openai/codex/commit/30a9e69edd5c433dce81f5b81f16f141e27d546f)

**Feature flags**
- added `compress_skill_paths` (UnderDevelopment, off by default)
- added `defer_goal_tools` (Stable, on by default)
- changed `omit_skill_descriptions` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"

**Commits that touched these files**
- [#65757](https://github.com/openai/codex/pull/65757) Load goal tools on demand by default (#65757) (2026-12-04 19:31 UTC)
- [#65791](https://github.com/openai/codex/pull/65791) Compress reconstructible host skill paths in prompts (#65791) (2026-12-04 22:57 UTC)
- [#65812](https://github.com/openai/codex/pull/65812) Omit skill descriptions from model-facing catalogs by default (#65812) (2026-12-05 01:22 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/44d12036a1f3...30a9e69edd5c)

## 2026-12-04 18:56 UTC · [`openai/codex@44d12036a1f3`](https://github.com/openai/codex/commit/44d12036a1f3982905710e776e14094b32ab309f)

**Feature flags**
- added `omit_tool_namespace_descriptions` (UnderDevelopment, off by default)
- changed `command_sessions_world_state` default_enabled: False → True; stage: "Removed" → "Stable"

**Commits that touched these files**
- [#65680](https://github.com/openai/codex/pull/65680) Add names-only hints for deferred tool namespaces (#65680) (2026-12-04 11:13 UTC)
- [#65746](https://github.com/openai/codex/pull/65746) Make command session world-state updates configurable (#65746) (2026-12-04 18:34 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/f5089a5a6a9c...44d12036a1f3)

## 2026-12-04 09:58 UTC · [`openai/codex@f5089a5a6a9c`](https://github.com/openai/codex/commit/f5089a5a6a9c07719eaf648e8fb0f896ccdfc685)

**Feature flags**
- added `code_mode_schema_composition` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#65597](https://github.com/openai/codex/pull/65597) Preserve JSON Schema constraints in Code Mode signatures (#65597) (2026-12-03 23:53 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/f671c95228bf...f5089a5a6a9c)

## 2026-12-03 19:26 UTC · [`openai/codex@f671c95228bf`](https://github.com/openai/codex/commit/f671c95228bf910f6de0e95b0088a4d5d8f400de)

**Feature flags**
- added `pets` (Stable, on by default)
- added `pets_creation` (Stable, on by default)

**Model IDs anywhere in source**
- removed `o3`

**Commits that touched these files**
- [#65371](https://github.com/openai/codex/pull/65371) Add feature flags for pets and custom pet creation (#65371) (2026-12-03 01:12 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/d67d903b6131...f671c95228bf)

## 2026-12-02 17:53 UTC · [`openai/codex@d67d903b6131`](https://github.com/openai/codex/commit/d67d903b613126ac331b3e2ed27e9fb0b8d12fcd)

**Feature flags**
- added `mcp_refresh_reason_telemetry` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#65120](https://github.com/openai/codex/pull/65120) Record why MCP runtimes refresh (#65120) (2026-12-02 00:41 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/997204b7f9e5...d67d903b6131)

## 2026-12-01 22:42 UTC · [`openai/codex@997204b7f9e5`](https://github.com/openai/codex/commit/997204b7f9e54013dd4881fe3091481ca21f6e4c)

**Feature flags**
- added `code_mode_all_tools_schema` (UnderDevelopment, off by default)
- changed `command_sessions_world_state` stage: "UnderDevelopment" → "Removed"

**Commits that touched these files**
- [#64939](https://github.com/openai/codex/pull/64939) Expose TypeScript signatures in Code Mode's `ALL_TOOLS` (#64939) (2026-12-01 06:54 UTC)
- [#64993](https://github.com/openai/codex/pull/64993) Always track retained command sessions in world state (#64993) (2026-12-01 13:42 UTC)
- [#65027](https://github.com/openai/codex/pull/65027) Make Guardian V3 housekeeper batch size configurable (#65027) (2026-12-01 16:38 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/092fc09d9a5c...997204b7f9e5)

## 2026-12-01 04:07 UTC · [`openai/codex@092fc09d9a5c`](https://github.com/openai/codex/commit/092fc09d9a5cfa67a512b4af673cc0ba7dc4402a)

**Feature flags**
- changed `gateway_setup_wizard` default_enabled: False → True
- changed `gcp_setup_wizard` default_enabled: False → True

**Commits that touched these files**
- [#64791](https://github.com/openai/codex/pull/64791) Enable the gateway setup wizard by default (#64791) (2026-11-30 19:07 UTC)
- [#64795](https://github.com/openai/codex/pull/64795) Enable the Google Cloud Vertex AI setup wizard by default (#64795) (2026-11-30 19:22 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/bda8fc3c042a...092fc09d9a5c)

## 2026-11-30 13:18 UTC · [`openai/codex@bda8fc3c042a`](https://github.com/openai/codex/commit/bda8fc3c042a6035e2349500e625633be0eeb454)

**Feature flags**
- changed `guardian_native_action_framing` stage: "UnderDevelopment" → "Removed"

**Commits that touched these files**
- [#64729](https://github.com/openai/codex/pull/64729) Frame pending native multi-agent calls in Guardian reviews (#64729) (2026-11-30 12:52 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/b9e830fb986a...bda8fc3c042a)

## 2026-11-27 00:03 UTC · [`openai/codex@b9e830fb986a`](https://github.com/openai/codex/commit/b9e830fb986ae478ce59c3c97408bdfa1bd5ddab)

**Feature flags**
- added `guardianv3.shadow_enabled` (UnderDevelopment, off by default)
- removed `guardianv3_shadow`

**Commits that touched these files**
- [#64187](https://github.com/openai/codex/pull/64187) Configure Guardian V3 shadow reviews from the root thread (#64187) (2026-11-26 17:16 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/d0b140efb5d3...b9e830fb986a)

## 2026-11-26 15:39 UTC · [`openai/codex@d0b140efb5d3`](https://github.com/openai/codex/commit/d0b140efb5d326ae481d77aaf40b925226a74cae)

**Feature flags**
- added `compact_filesystem_context` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#64164](https://github.com/openai/codex/pull/64164) Add compact filesystem context for workspace-write profiles (#64164) (2026-11-26 15:09 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/80ea5901ad7f...d0b140efb5d3)

## 2026-11-25 23:15 UTC · [`openai/codex@80ea5901ad7f`](https://github.com/openai/codex/commit/80ea5901ad7f53b1f6478a33f5fd51ffc2676d33)

**Feature flags**
- added `guardianv3_shadow` (UnderDevelopment, off by default)
- changed `skill_search` default_enabled: True → False; stage: "Stable" → "Removed"

**Commits that touched these files**
- [#63949](https://github.com/openai/codex/pull/63949) Add opt-in shadow intake for Guardian V3 (#63949) (2026-11-25 16:07 UTC)
- [#63993](https://github.com/openai/codex/pull/63993) Remove the shadow skill ranking experiment (#63993) (2026-11-25 22:41 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/d3ca5182df45...80ea5901ad7f)

## 2026-11-25 14:28 UTC · [`openai/codex@d3ca5182df45`](https://github.com/openai/codex/commit/d3ca5182df452f8fdd9963e361ad16fe69f85217)

**Feature flags**
- changed `mcp_shared_repl_cwd` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"

**Commits that touched these files**
- [#63821](https://github.com/openai/codex/pull/63821) Enable fixed launch directories for shared MCP REPL servers (#63821) (2026-11-25 04:07 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/87de5e932dd0...d3ca5182df45)

## 2026-11-25 04:03 UTC · [`openai/codex@87de5e932dd0`](https://github.com/openai/codex/commit/87de5e932dd03bb9efece4a6dd3eab4c5de45701)

**Feature flags**
- added `statsig_gates` (UnderDevelopment, off by default)

**chatgpt.com / openai.com URLs**
- added `https://ab.chatgpt.com/v1/initialize`
- added `https://ab.chatgpt.com/v1/rgstr`
- added `https://ab.chatgpt.com/v1/sdk_exception`

**Commits that touched these files**
- [#63780](https://github.com/openai/codex/pull/63780) Add opt-in Statsig initialization to Codex core (#63780) (2026-11-25 00:28 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/32f77f824d9e...87de5e932dd0)

## 2026-11-24 20:50 UTC · [`openai/codex@32f77f824d9e`](https://github.com/openai/codex/commit/32f77f824d9e84e8cc7d16a836225c118c4f6a30)

**Feature flags**
- added `guardian_native_action_framing` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#63649](https://github.com/openai/codex/pull/63649) Frame pending native agent calls as Guardian approval requests (#63649) (2026-11-24 14:20 UTC)
- [#63730](https://github.com/openai/codex/pull/63730) Allow async user messages through code mode (#63730) (2026-11-24 19:56 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/8e757686c1ba...32f77f824d9e)

## 2026-11-24 10:28 UTC · [`openai/codex@8e757686c1ba`](https://github.com/openai/codex/commit/8e757686c1ba2d4dc0864edfb8aa286f7029d90d)

**Feature flags**
- added `code_mode_mcp_result_dedup` (UnderDevelopment, off by default)
- added `defer_image_generation` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#63540](https://github.com/openai/codex/pull/63540) Deduplicate MCP text fallbacks in Code Mode output (#63540) (2026-11-24 04:49 UTC)
- [#63594](https://github.com/openai/codex/pull/63594) Add opt-in deferred image generation in code mode (#63594) (2026-11-24 09:52 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/98f8a3311ba7...8e757686c1ba)

## 2026-11-24 00:42 UTC · [`openai/codex@98f8a3311ba7`](https://github.com/openai/codex/commit/98f8a3311ba7cac785e570713127e9127af4043a)

**Model IDs anywhere in source**
- added `gpt-5.4-nano` (first seen in `codex-rs/core/src/compact_remote_v2_attempt.rs`)
- changed `gpt-5.2`: "codex-rs/tui/src/chatwidget/model_popups.rs" → "codex-rs/core/src/compact_remote_v2_attempt.rs"
- changed `gpt-5.2-codex`: "codex-rs/tui/src/bottom_pane/status_surface_preview.rs" → "codex-rs/core/src/compact_remote_v2_attempt.rs"

**Commits that touched these files**
- [#63320](https://github.com/openai/codex/pull/63320) Preserve structured output format during remote compaction (#63320) (2026-11-23 12:17 UTC)
- [#63381](https://github.com/openai/codex/pull/63381) Omit final-answer schemas from legacy remote compaction (#63381) (2026-11-23 17:11 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/ddfaef91b258...98f8a3311ba7)

## 2026-11-21 08:10 UTC · [`openai/codex@ddfaef91b258`](https://github.com/openai/codex/commit/ddfaef91b258da5a0217951ed5f6e0039add5e02)

**Feature flags**
- added `web_search_indexed_default` (Stable, off by default)
- changed `concurrent_reasoning_summaries` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"

**Commits that touched these files**
- [#62894](https://github.com/openai/codex/pull/62894) Add an opt-in indexed web search default (#62894) (2026-11-21 04:05 UTC)
- [#62903](https://github.com/openai/codex/pull/62903) Enable concurrent reasoning summaries by default (#62903) (2026-11-21 05:42 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/4e9ce8fa9e76...ddfaef91b258)

## 2026-11-20 19:13 UTC · [`openai/codex@4e9ce8fa9e76`](https://github.com/openai/codex/commit/4e9ce8fa9e7649ec58601a3d61da7a086da75500)

**Feature flags**
- removed `hosted_search_policy`

**Commits that touched these files**
- [#62808](https://github.com/openai/codex/pull/62808) Remove model-selected Search MCP routing (#62808) (2026-11-20 17:46 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/076ac7856b12...4e9ce8fa9e76)

## 2026-11-20 11:18 UTC · [`openai/codex@076ac7856b12`](https://github.com/openai/codex/commit/076ac7856b1235947f271930bd7437bae54a0dfc)

**Feature flags**
- added `daemon_updates` (Stable, on by default)

**Commits that touched these files**
- [#62690](https://github.com/openai/codex/pull/62690) Let administrators disable Codex daemon updates (#62690) (2026-11-20 07:14 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/75f2d93e7cac...076ac7856b12)

## 2026-11-19 21:46 UTC · [`openai/codex@75f2d93e7cac`](https://github.com/openai/codex/commit/75f2d93e7cac9fc63540b786b8adc0f3e205b5dc)

**Feature flags**
- changed `mcp_connection_sharing` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"

**Commits that touched these files**
- [#62552](https://github.com/openai/codex/pull/62552) Enable MCP connection sharing by default (#62552) (2026-11-19 16:56 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/39c29c3bb620...75f2d93e7cac)

## 2026-11-19 13:29 UTC · [`openai/codex@39c29c3bb620`](https://github.com/openai/codex/commit/39c29c3bb620f91e84a3bb266bb496dfb697c101)

**Feature flags**
- changed `code_mode_host_grpc` default_enabled: True → False; stage: "Stable" → "Removed"

**Commits that touched these files**
- [#62476](https://github.com/openai/codex/pull/62476) Use gRPC for all code-mode host connections (#62476) (2026-11-19 09:37 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/b5d9f7116e25...39c29c3bb620)

## 2026-11-19 04:14 UTC · [`openai/codex@b5d9f7116e25`](https://github.com/openai/codex/commit/b5d9f7116e256e59f4a036c1c3e18979994598c4)

**Feature flags**
- added `connector_tool_result_passthrough` (UnderDevelopment, off by default)
- changed `tui_extensions_statusline` description: None → "Restart the TUI, then use /statusline."; name: None → "Custom status line"; stage: "UnderDevelopment" → "Experimental"

**Commits that touched these files**
- [#62387](https://github.com/openai/codex/pull/62387) Expose custom status lines in `/experimental` (#62387) (2026-11-19 00:59 UTC)
- [#62392](https://github.com/openai/codex/pull/62392) Pass eligible connector results through to ChatGPT Responses (#62392) (2026-11-19 01:27 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/8e9746b19d20...b5d9f7116e25)

## 2026-11-18 23:02 UTC · [`openai/codex@8e9746b19d20`](https://github.com/openai/codex/commit/8e9746b19d20539ab3fbce5d69a4e0cd09b27305)

**Feature flags**
- changed `mcp_lazy_stdio_startup` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"

**Commits that touched these files**
- [#62366](https://github.com/openai/codex/pull/62366) Enable lazy startup for stdio MCP servers by default (#62366) (2026-11-18 21:30 UTC)
- [#62372](https://github.com/openai/codex/pull/62372) Make Guardian V3 routing and retrieval guidance configurable (#62372) (2026-11-18 21:56 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/081f205f423e...8e9746b19d20)

## 2026-11-18 16:22 UTC · [`openai/codex@081f205f423e`](https://github.com/openai/codex/commit/081f205f423eb2a4db54318e7ded3b074aeb5532)

**Feature flags**
- added `realtime_frames_local` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#62215](https://github.com/openai/codex/pull/62215) Resolve Linux sandbox mode once before launching the helper (#62215) (2026-11-18 07:23 UTC)
- [#62271](https://github.com/openai/codex/pull/62271) Gate local realtime frame history on paginated storage (#62271) (2026-11-18 12:55 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/18d82cf7eb77...081f205f423e)

## 2026-11-17 23:52 UTC · [`openai/codex@18d82cf7eb77`](https://github.com/openai/codex/commit/18d82cf7eb77d4047d79909e1ecae0b5ee22f0af)

**Models in the bundled catalog**
- added `gpt-6.2-astra` ("GPT-6.2-Astra", visibility list, context_window 272000)
- added `gpt-6.2-sol` ("GPT-6.2-Sol", visibility list, context_window 500000)
- changed `gpt-5.6-luna` description: "Older fast and efficient model." → "Legacy fast model for simpler tasks."; priority: 9 → 10
- changed `gpt-5.6-sol` description: "Older generation workhorse model." → "Legacy model for coding and everyday work."; priority: 5 → 8
- changed `gpt-5.6-terra` description: "Older balanced model for straightforward work." → "Legacy balanced model for agentic coding."; priority: 8 → 9
- changed `gpt-6-astra` description: "Frontier intelligence for the most demanding work." → "Previous generation model for complex coding and professional work."; priority: 2 → 5
- changed `gpt-6-luna` priority: 4 → 7
- changed `gpt-6-sol` description: "Previous generation workhorse model." → "Legacy model for coding and everyday work."; priority: 3 → 6
- changed `gpt-6.1-sol` context_window: 272000 → 500000; description: "Latest workhorse model for coding and everyday work." → "Previous generation model for coding and everyday work."; priority: 1 → 4
- changed `gpt-6.1-terra` description: "GPT-6.1 Terra Codex model." → "Efficient model that excels at visual understanding and computer use."; priority: 7 → 3

**Commits that touched these files**
- [#62106](https://github.com/openai/codex/pull/62106) Add GPT-6.2 Sol and Astra to model catalogs (#62106) (2026-11-17 20:04 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/7fb4014d52b5...18d82cf7eb77)

## 2026-11-17 07:36 UTC · [`openai/codex@7fb4014d52b5`](https://github.com/openai/codex/commit/7fb4014d52b5bc5049c389f9df015ff8c7e6e37c)

**Feature flags**
- added `guardian_nested_approval_context` (UnderDevelopment, off by default)
- added `restored_history_prewarm` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#61946](https://github.com/openai/codex/pull/61946) Include enclosing tool context in nested Guardian approvals (#61946) (2026-11-17 02:31 UTC)
- [#61959](https://github.com/openai/codex/pull/61959) Prewarm restored file images on cold resume (#61959) (2026-11-17 03:48 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/56e43660f8c8...7fb4014d52b5)

## 2026-11-16 23:51 UTC · [`openai/codex@56e43660f8c8`](https://github.com/openai/codex/commit/56e43660f8c8743a43117da53add23c0608e6a8e)

**Feature flags**
- added `utc_environment_date` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#61897](https://github.com/openai/codex/pull/61897) Add opt-in UTC dates to environment context (#61897) (2026-11-16 22:27 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/b1573f102413...56e43660f8c8)

## 2026-11-14 15:42 UTC · [`openai/codex@b1573f102413`](https://github.com/openai/codex/commit/b1573f102413e96a6481087922bf425231222dee)

**Feature flags**
- added `per_environment_context` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#61494](https://github.com/openai/codex/pull/61494) Describe context and permissions per environment behind a feature flag (#61494) (2026-11-14 09:43 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/d659419fe7f7...b1573f102413)

## 2026-11-14 08:50 UTC · [`openai/codex@d659419fe7f7`](https://github.com/openai/codex/commit/d659419fe7f7a9a32295ec9d1995a98f4b3f4a20)

**Feature flags**
- added `mcp_shared_repl_cwd` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#61444](https://github.com/openai/codex/pull/61444) Add process-local launch directories for shared MCP servers (#61444) (2026-11-14 01:54 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/9825e4b2fe69...d659419fe7f7)

## 2026-11-14 01:51 UTC · [`openai/codex@9825e4b2fe69`](https://github.com/openai/codex/commit/9825e4b2fe69d997dbf533e228445d50095e6ba8)

**Feature flags**
- added `file_backed_tool_audio` (UnderDevelopment, off by default)
- changed `incremental_tools_legacy` default_enabled: False → True

**chatgpt.com / openai.com URLs**
- added `https://chatgpt.com/admin/status-and-access`
- added `https://help.openai.com/en/articles/20001258-openai-daybreak-trusted-access-for-cyber-overview#reduced-refusals-behavior-by-model`

**Commits that touched these files**
- [#61394](https://github.com/openai/codex/pull/61394) Add opt-in file-backed tool audio (#61394) (2026-11-13 23:02 UTC)
- [#61426](https://github.com/openai/codex/pull/61426) Enable incremental tools by default for Amazon Bedrock (#61426) (2026-11-14 00:56 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/a46c5be77eac...9825e4b2fe69)

## 2026-11-13 21:39 UTC · [`openai/codex@a46c5be77eac`](https://github.com/openai/codex/commit/a46c5be77eac0dc856f677a099a6a7702edd578b)

**Feature flags**
- added `safe_image_decoder` (UnderDevelopment, off by default)
- changed `tui_workspace` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"

**Commits that touched these files**
- [#61341](https://github.com/openai/codex/pull/61341) Add opt-in prompt image sanitization (#61341) (2026-11-13 18:44 UTC)
- [#61352](https://github.com/openai/codex/pull/61352) Mark the TUI workspace as stable and enable it by default (#61352) (2026-11-13 18:49 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/504558955012...a46c5be77eac)

## 2026-11-13 07:22 UTC · [`openai/codex@504558955012`](https://github.com/openai/codex/commit/5045589550122ec4f073d10e3d66a0813bcb7be0)

**Model IDs anywhere in source**
- added `gpt-live-1.1-codex` (first seen in `codex-rs/core/src/realtime_conversation.rs`)
- removed `gpt-live-1-codex`

**Commits that touched these files**
- [#61259](https://github.com/openai/codex/pull/61259) Update realtime model and honor provider-specific voice defaults (#61259) (2026-11-13 05:04 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/83a23c09366d...504558955012)

## 2026-11-13 00:30 UTC · [`openai/codex@83a23c09366d`](https://github.com/openai/codex/commit/83a23c09366d82cd0cb469c64c3e55d04d71c87a)

**Feature flags**
- added `catalog_apps_instructions` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#61213](https://github.com/openai/codex/pull/61213) Support model catalog Apps usage instructions (#61213) (2026-11-13 00:29 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/6bfdc75f0d9e...83a23c09366d)

## 2026-11-12 03:06 UTC · [`openai/codex@6bfdc75f0d9e`](https://github.com/openai/codex/commit/6bfdc75f0d9e6fae313234f694839866d7c63c39)

**Feature flags**
- added `multi_environment_mcp` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#60905](https://github.com/openai/codex/pull/60905) Keep same-named MCP servers separate across environments (#60905) (2026-11-11 23:36 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/392ced7d3a91...6bfdc75f0d9e)

## 2026-11-11 22:11 UTC · [`openai/codex@392ced7d3a91`](https://github.com/openai/codex/commit/392ced7d3a9160fd35d40c606359869215f50522)

**Feature flags**
- added `incremental_tools_legacy_gcp` (Stable, on by default)
- changed `incremental_tools_legacy` stage: "UnderDevelopment" → "Stable"

**Commits that touched these files**
- [#60848](https://github.com/openai/codex/pull/60848) Enable incremental tool declarations by default for GCP (#60848) (2026-11-11 19:18 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/e58bf8f5233b...392ced7d3a91)

## 2026-11-11 15:24 UTC · [`openai/codex@e58bf8f5233b`](https://github.com/openai/codex/commit/e58bf8f5233b51e7cd1679d947e3028c1ed91b06)

**Feature flags**
- added `daybreak_program_propagation` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#60617](https://github.com/openai/codex/pull/60617) Support incremental tool declarations on GCP (#60617) (2026-11-10 16:13 UTC)
- [#60749](https://github.com/openai/codex/pull/60749) Capture saved Daybreak preferences for native helpers (#60749) (2026-11-11 07:39 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/b32ada5320b0...e58bf8f5233b)

## 2026-11-10 12:25 UTC · [`openai/codex@b32ada5320b0`](https://github.com/openai/codex/commit/b32ada5320b043bde03a10edab6b88fc126812b4)

**chatgpt.com / openai.com URLs**
- added `https://codex-portals.api.openai.com`

[Full diff since the last change](https://github.com/openai/codex/compare/551fc719d67b...b32ada5320b0)

## 2026-11-10 03:50 UTC · [`openai/codex@551fc719d67b`](https://github.com/openai/codex/commit/551fc719d67b69997a5997d6a3f187a72ca2ab74)

**Feature flags**
- changed `untrusted_as_tool_output` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"

**Commits that touched these files**
- [#60487](https://github.com/openai/codex/pull/60487) Enable untrusted context tool outputs by default (#60487) (2026-11-10 01:30 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/f5ac7a757e8f...551fc719d67b)

## 2026-11-07 06:58 UTC · [`openai/codex@f5ac7a757e8f`](https://github.com/openai/codex/commit/f5ac7a757e8f6f4fe922f3daab0fcaba02f1fa72)

**Feature flags**
- added `mcp_lazy_stdio_startup` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#60027](https://github.com/openai/codex/pull/60027) Keep configured status lines on the native renderer (#60027) (2026-11-07 01:51 UTC)
- [#60039](https://github.com/openai/codex/pull/60039) Add opt-in lazy startup for cached stdio MCP servers (#60039) (2026-11-07 02:28 UTC)
- [#60040](https://github.com/openai/codex/pull/60040) Restrict legacy incremental tools to Amazon Bedrock providers (#60040) (2026-11-07 02:37 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/10cf2b9ea230...f5ac7a757e8f)

## 2026-11-07 00:51 UTC · [`openai/codex@10cf2b9ea230`](https://github.com/openai/codex/commit/10cf2b9ea230ccad1aa6b66cb7ff45231daaf056)

**Feature flags**
- added `gateway_setup_wizard` (Stable, off by default)

**Commits that touched these files**
- [#60009](https://github.com/openai/codex/pull/60009) Add custom gateway selection to TUI sign-in (#60009) (2026-11-06 23:35 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/1be4eb123e5f...10cf2b9ea230)

## 2026-11-06 21:00 UTC · [`openai/codex@1be4eb123e5f`](https://github.com/openai/codex/commit/1be4eb123e5f870cfdee701dee171801cab39c66)

**Feature flags**
- changed `code_mode_host_grpc` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"
- changed `code_mode_host_output_truncation` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"

**Commits that touched these files**
- [#59973](https://github.com/openai/codex/pull/59973) Enable gRPC and host output truncation by default for Code Mode (#59973) (2026-11-06 20:29 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/55897425e839...1be4eb123e5f)

## 2026-11-06 07:15 UTC · [`openai/codex@55897425e839`](https://github.com/openai/codex/commit/55897425e839d943a744c658701445ff732568a0)

**Feature flags**
- added `incremental_tools_legacy` (UnderDevelopment, off by default)
- changed `plugin_discovery_prefetch` default_enabled: True → False; stage: "Stable" → "Removed"

**chatgpt.com / openai.com URLs**
- added `https://codex-cloud-backend.chatgpt.com`

**Commits that touched these files**
- [#59659](https://github.com/openai/codex/pull/59659) Resample Guardian denials with the original request (#59659) (2026-11-05 13:38 UTC)
- [#59768](https://github.com/openai/codex/pull/59768) Stop prefetching plugin discovery at app-server startup (#59768) (2026-11-06 00:23 UTC)
- [#59832](https://github.com/openai/codex/pull/59832) Add opt-in incremental tools for regular OpenAI Responses (#59832) (2026-11-06 06:07 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/2be3dd3ff3af...55897425e839)

## 2026-11-05 11:36 UTC · [`openai/codex@2be3dd3ff3af`](https://github.com/openai/codex/commit/2be3dd3ff3afe74205ed341e1eec2ed8f298ee48)

**Feature flags**
- added `async_compaction_root_only` (UnderDevelopment, off by default)
- added `command_sessions_world_state` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#59598](https://github.com/openai/codex/pull/59598) Add a root-only option for background compaction (#59598) (2026-11-05 07:59 UTC)
- [#59633](https://github.com/openai/codex/pull/59633) Expose retained command sessions in incremental world state (#59633) (2026-11-05 11:14 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/c90354172c5c...2be3dd3ff3af)

## 2026-11-05 03:41 UTC · [`openai/codex@c90354172c5c`](https://github.com/openai/codex/commit/c90354172c5c49535b122443e9a8ed52c2233b80)

**chatgpt.com / openai.com URLs**
- added `https://platform.openai.com/tokenizer`

[Full diff since the last change](https://github.com/openai/codex/compare/763faa6ee4b6...c90354172c5c)

## 2026-11-04 23:29 UTC · [`openai/codex@763faa6ee4b6`](https://github.com/openai/codex/commit/763faa6ee4b67d4234a6d71afa9d4e98ed9f91f0)

**Feature flags**
- changed `multi_agent` stage: "Stable" → "Deprecated"

**Commits that touched these files**
- [#59479](https://github.com/openai/codex/pull/59479) Deprecate the `multi_agent` feature flag (#59479) (2026-11-04 19:57 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/ba057e43758c...763faa6ee4b6)

## 2026-11-04 17:54 UTC · [`openai/codex@ba057e43758c`](https://github.com/openai/codex/commit/ba057e43758cb19beead2af9df19d10756cc4100)

**Feature flags**
- changed `daemon_auto_start` stage: "Removed" → "Stable"

**Commits that touched these files**
- [#59444](https://github.com/openai/codex/pull/59444) Add opt-in elastic budgeting for synchronous Guardian reviews (#59444) (2026-11-04 16:33 UTC)
- [#59447](https://github.com/openai/codex/pull/59447) Restore the daemon auto-start feature flag (#59447) (2026-11-04 16:46 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/75aba6768a32...ba057e43758c)

## 2026-11-04 02:39 UTC · [`openai/codex@75aba6768a32`](https://github.com/openai/codex/commit/75aba6768a32622f145f97c6ce6c46fd92f4271a)

**Feature flags**
- changed `unified_image_budget` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"

**Commits that touched these files**
- [#59282](https://github.com/openai/codex/pull/59282) Enable unified image budgeting by default (#59282) (2026-11-04 01:24 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/943a21829d0b...75aba6768a32)

## 2026-11-03 22:28 UTC · [`openai/codex@943a21829d0b`](https://github.com/openai/codex/commit/943a21829d0bc3462a725f9fb3cb704c21b64b91)

**Feature flags**
- added `guardian_include_additional_context` (Stable, on by default)

**Commits that touched these files**
- [#59238](https://github.com/openai/codex/pull/59238) Register the Guardian additional-context feature flag (#59238) (2026-11-03 21:53 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/ac558e2a3264...943a21829d0b)

## 2026-11-03 17:15 UTC · [`openai/codex@ac558e2a3264`](https://github.com/openai/codex/commit/ac558e2a3264e1025fd8025fdd71d03dfbe8c86e)

**Feature flags**
- added `guardian_denial_reconsideration` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#59107](https://github.com/openai/codex/pull/59107) Add opt-in reconsideration of Guardian denials (#59107) (2026-11-03 09:51 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/ac91c14443c1...ac558e2a3264)

## 2026-11-03 09:20 UTC · [`openai/codex@ac91c14443c1`](https://github.com/openai/codex/commit/ac91c14443c11c4279a9305099354e443c6fa7d4)

**Feature flags**
- added `hosted_search_policy` (UnderDevelopment, off by default)
- added `image_generation_animation` (UnderDevelopment, off by default)
- changed `code_mode_only_strict_3p_tools` stage: "Removed" → "UnderDevelopment"

**Commits that touched these files**
- [#59033](https://github.com/openai/codex/pull/59033) Add web search provider metadata and configuration (#59033) (2026-11-03 01:58 UTC)
- [#59071](https://github.com/openai/codex/pull/59071) Enforce strict third-party tool deferral in Code Mode Only (#59071) (2026-11-03 06:05 UTC)
- [#59073](https://github.com/openai/codex/pull/59073) Add optional animated GIF output to image generation (#59073) (2026-11-03 06:24 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/f58acd6ede31...ac91c14443c1)

## 2026-11-03 01:49 UTC · [`openai/codex@f58acd6ede31`](https://github.com/openai/codex/commit/f58acd6ede312266a7a0eaa63fd8dadacb4de239)

**Feature flags**
- added `agent_message_board_mcp` (UnderDevelopment, off by default)
- added `tui_workspace` (UnderDevelopment, off by default)
- changed `code_mode_only_strict_3p_tools` stage: "UnderDevelopment" → "Removed"
- changed `retain_client_tool_outputs` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"

**Commits that touched these files**
- [#58964](https://github.com/openai/codex/pull/58964) Stabilize and enable client tool output retention by default (#58964) (2026-11-02 20:11 UTC)
- [#58973](https://github.com/openai/codex/pull/58973) Add opt-in MCP discovery for in-memory agent message boards (#58973) (2026-11-02 20:34 UTC)
- [#58992](https://github.com/openai/codex/pull/58992) Add opt-in side conversation panes to the TUI (#58992) (2026-11-02 21:47 UTC)
- [#59025](https://github.com/openai/codex/pull/59025) Remove strict third-party tool deferral in Code Mode Only (#59025) (2026-11-03 01:31 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/43ad1cbf3016...f58acd6ede31)

## 2026-11-02 19:37 UTC · [`openai/codex@43ad1cbf3016`](https://github.com/openai/codex/commit/43ad1cbf3016e9944b3b5d0b0e127ce7148c9d7c)

**Feature flags**
- added `cli_resume_account_check` (UnderDevelopment, off by default)
- changed `daemon_auto_start` stage: "Stable" → "Removed"

**chatgpt.com / openai.com URLs**
- added `https://gov.api.openai.com/v1`

**Commits that touched these files**
- [#58890](https://github.com/openai/codex/pull/58890) Add a feature-gated account check for CLI thread resume (#58890) (2026-11-02 13:51 UTC)
- [#58940](https://github.com/openai/codex/pull/58940) Retire the daemon_auto_start feature flag (#58940) (2026-11-02 18:31 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/5a7353f0401b...43ad1cbf3016)

## 2026-10-30 21:06 UTC · [`openai/codex@5a7353f0401b`](https://github.com/openai/codex/commit/5a7353f0401b970c44cf7d428ef23d74f3c366d5)

**Feature flags**
- added `suppress_model_change_announcements` (Stable, off by default)
- changed `deferred_tool_world_state` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"

**Commits that touched these files**
- [#58405](https://github.com/openai/codex/pull/58405) Add an option to suppress incremental model change announcements (#58405) (2026-10-30 18:19 UTC)
- [#58410](https://github.com/openai/codex/pull/58410) Enable deferred tool world state by default (#58410) (2026-10-30 18:33 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/a727f1f11ae0...5a7353f0401b)

## 2026-10-30 16:38 UTC · [`openai/codex@a727f1f11ae0`](https://github.com/openai/codex/commit/a727f1f11ae06dcb196cd028a31900dbfd2f68ed)

**Feature flags**
- added `apps_early_resource_discovery` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#58352](https://github.com/openai/codex/pull/58352) Allow Apps catalog discovery before the initial tool inventory completes (#58352) (2026-10-30 14:47 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/708e3e2c7014...a727f1f11ae0)

## 2026-10-29 23:30 UTC · [`openai/codex@708e3e2c7014`](https://github.com/openai/codex/commit/708e3e2c70142c75682a375669ca60754f76976d)

**Feature flags**
- added `code_mode_host_output_truncation` (UnderDevelopment, off by default)
- changed `respect_system_proxy` description: None → "Use macOS or Windows system proxy settings for Codex requests."; name: None → "System proxy"; stage: "UnderDevelopment" → "Experimental"

**Commits that touched these files**
- [#58157](https://github.com/openai/codex/pull/58157) Expose system proxy support as an experimental setting (#58157) (2026-10-29 19:16 UTC)
- [#58159](https://github.com/openai/codex/pull/58159) Add a feature flag for code-mode host output truncation (#58159) (2026-10-29 19:29 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/184c9c555ec7...708e3e2c7014)

## 2026-10-29 19:15 UTC · [`openai/codex@184c9c555ec7`](https://github.com/openai/codex/commit/184c9c555ec7b30bacde5a5bdfa92ff156315aa3)

**Feature flags**
- added `incremental_exec_tools` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#58122](https://github.com/openai/codex/pull/58122) Add an incremental exec tools feature flag (#58122) (2026-10-29 16:41 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/23934d31b15b...184c9c555ec7)

## 2026-10-29 06:19 UTC · [`openai/codex@23934d31b15b`](https://github.com/openai/codex/commit/23934d31b15b1127c83535f84854e5009f7cd51d)

**Feature flags**
- added `tui_extensions_statusline` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#57970](https://github.com/openai/codex/pull/57970) Add an experimental UI tree renderer for the status line (#57970) (2026-10-29 03:07 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/f276b82185f0...23934d31b15b)

## 2026-10-29 00:16 UTC · [`openai/codex@f276b82185f0`](https://github.com/openai/codex/commit/f276b82185f021e7b8d532a3851413bc79a67594)

**Feature flags**
- added `gcp_setup_wizard` (Stable, off by default)
- added `interrupt_on_cancel` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#57857](https://github.com/openai/codex/pull/57857) Add Google Cloud Vertex AI setup to TUI onboarding (#57857) (2026-10-28 23:06 UTC)
- [#57864](https://github.com/openai/codex/pull/57864) Allow upstream interruption when canceling Responses Lite turns (#57864) (2026-10-29 00:03 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/4d3ed3f3b47d...f276b82185f0)

## 2026-10-27 18:37 UTC · [`openai/codex@4d3ed3f3b47d`](https://github.com/openai/codex/commit/4d3ed3f3b47d39f8fe0b60df74a20f528b6fc618)

**Feature flags**
- added `omit_skill_descriptions` (UnderDevelopment, off by default)
- changed `code_mode_tool_description_first` stage: "UnderDevelopment" → "Removed"

**Commits that touched these files**
- [#57451](https://github.com/openai/codex/pull/57451) Route state-changing multi-agent calls through Guardian review (#57451) (2026-10-27 13:21 UTC)
- [#57462](https://github.com/openai/codex/pull/57462) Always put Code Mode tool descriptions before namespace descriptions (#57462) (2026-10-27 14:14 UTC)
- [#57500](https://github.com/openai/codex/pull/57500) Add an option to omit descriptions from skill catalogs (#57500) (2026-10-27 16:16 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/a5ef02e56147...4d3ed3f3b47d)

## 2026-10-27 12:46 UTC · [`openai/codex@a5ef02e56147`](https://github.com/openai/codex/commit/a5ef02e56147c4c3da493655fd5e2c64db13210f)

**Feature flags**
- added `guardian_native_multi_agent_history` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#57441](https://github.com/openai/codex/pull/57441) Add Guardian native multi-agent history feature flag (#57441) (2026-10-27 12:28 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/ce7adb6a31f2...a5ef02e56147)

## 2026-10-27 01:21 UTC · [`openai/codex@ce7adb6a31f2`](https://github.com/openai/codex/commit/ce7adb6a31f2909a48afa538c2cdb7a6254a0e4b)

**Models in the bundled catalog**
- added `gpt-6.1-terra` ("GPT-6.1 Terra", visibility list, context_window 500000)

**Feature flags**
- added `prediction_preserve_parent_tools` (Stable, on by default)
- added `simplified_selection_hints` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#57287](https://github.com/openai/codex/pull/57287) Preserve parent tool declarations in prediction forks (#57287) (2026-10-26 22:05 UTC)
- [#57293](https://github.com/openai/codex/pull/57293) Add GPT-6.1 Terra to model catalogs (#57293) (2026-10-26 22:13 UTC)
- [#57317](https://github.com/openai/codex/pull/57317) Add opt-in concise hints for explicitly selected plugins (#57317) (2026-10-27 00:52 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/716b4ec6dffc...ce7adb6a31f2)

## 2026-10-26 21:55 UTC · [`openai/codex@716b4ec6dffc`](https://github.com/openai/codex/commit/716b4ec6dffc7b23b1c598400bccb622551bf787)

**Feature flags**
- added `critical_path_timing` (UnderDevelopment, off by default)
- added `mcp_connection_sharing` (UnderDevelopment, off by default)
- added `plugin_discovery_prefetch` (Stable, on by default)
- added `skill_catalog_deltas` (UnderDevelopment, off by default)
- added `untrusted_as_tool_output` (UnderDevelopment, off by default)

**chatgpt.com / openai.com URLs**
- added `https://gov.chatgpt.com/backend-api/`
- added `https://gov.chatgpt.com/backend-api/codex`

**Commits that touched these files**
- [#57201](https://github.com/openai/codex/pull/57201) Capture direct-tool critical paths behind a feature flag (#57201) (2026-10-26 19:19 UTC)
- [#57204](https://github.com/openai/codex/pull/57204) Register the `untrusted_as_tool_output` feature flag (#57204) (2026-10-26 19:27 UTC)
- [#57210](https://github.com/openai/codex/pull/57210) Add opt-in protocol discovery for local stdio MCP servers (#57210) (2026-10-26 19:37 UTC)
- [#57211](https://github.com/openai/codex/pull/57211) Share eligible local stdio MCP connections across chats (#57211) (2026-10-26 19:37 UTC)
- [#57249](https://github.com/openai/codex/pull/57249) Allow disabling plugin discovery prefetch at app-server startup (#57249) (2026-10-26 20:54 UTC)
- [#57262](https://github.com/openai/codex/pull/57262) Add incremental skill catalogs behind `skill_catalog_deltas` (#57262) (2026-10-26 21:20 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/2839ed763bd3...716b4ec6dffc)

## 2026-10-23 15:24 UTC · [`openai/codex@2839ed763bd3`](https://github.com/openai/codex/commit/2839ed763bd3f404398e1f0c95bf4e2d172213c0)

**Feature flags**
- added `guardianv3` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#56459](https://github.com/openai/codex/pull/56459) Add Guardian V3 feature configuration (#56459) (2026-10-23 12:16 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/2f3fb111be71...2839ed763bd3)

## 2026-10-22 13:20 UTC · [`openai/codex@2f3fb111be71`](https://github.com/openai/codex/commit/2f3fb111be71d277c80bd5b96d9019748b921f5a)

**Feature flags**
- changed `reasoning_effort_override` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"

**Commits that touched these files**
- [#56163](https://github.com/openai/codex/pull/56163) Enable reasoning effort overrides by default (#56163) (2026-10-22 12:46 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/b337fe06b7d8...2f3fb111be71)

## 2026-10-22 10:08 UTC · [`openai/codex@b337fe06b7d8`](https://github.com/openai/codex/commit/b337fe06b7d8d6e5b42295e04c5e92c2b9c46567)

**Feature flags**
- added `guardian_recorded_items` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#56124](https://github.com/openai/codex/pull/56124) Forward Guardian reviewer events to parent raw-event subscribers (#56124) (2026-10-22 09:20 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/86e17e98c7f9...b337fe06b7d8)

## 2026-10-22 07:04 UTC · [`openai/codex@86e17e98c7f9`](https://github.com/openai/codex/commit/86e17e98c7f901277aeeb4649cf1b01462b082f2)

**Feature flags**
- added `tui_multi_backend` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#56097](https://github.com/openai/codex/pull/56097) Prepare TUI startup to accept multiple backend sessions (#56097) (2026-10-22 06:32 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/45179176e52a...86e17e98c7f9)

## 2026-10-22 01:19 UTC · [`openai/codex@45179176e52a`](https://github.com/openai/codex/commit/45179176e52ab890a3cf5ce47e8ab585e7295f7e)

**Feature flags**
- changed `bedrock_setup_wizard` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"

**Commits that touched these files**
- [#56033](https://github.com/openai/codex/pull/56033) Enable the Bedrock setup wizard by default (#56033) (2026-10-22 00:50 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/35757adb728b...45179176e52a)

## 2026-10-20 23:55 UTC · [`openai/codex@35757adb728b`](https://github.com/openai/codex/commit/35757adb728b268a1e75eabeb3e4cf9a6def5c18)

**Feature flags**
- changed `mcp_oauth_refresh_coordination` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"

**Commits that touched these files**
- [#55701](https://github.com/openai/codex/pull/55701) Enable MCP OAuth refresh coordination by default (#55701) (2026-10-20 23:42 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/cb00a6756945...35757adb728b)

## 2026-10-20 17:39 UTC · [`openai/codex@cb00a6756945`](https://github.com/openai/codex/commit/cb00a67569450aea2fdb1b1f31fc042fc0b5416f)

**Feature flags**
- added `runtime_agent_instances` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#55636](https://github.com/openai/codex/pull/55636) Add runtime assertion authentication modes and an auth provider (#55636) (2026-10-20 17:29 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/79a19cbb3008...cb00a6756945)

## 2026-10-19 23:13 UTC · [`openai/codex@79a19cbb3008`](https://github.com/openai/codex/commit/79a19cbb3008afe2882ccc2c5d93f02cde9a0823)

**chatgpt.com / openai.com URLs**
- added `https://auth.openai.com/agent/register`

[Full diff since the last change](https://github.com/openai/codex/compare/e64530972398...79a19cbb3008)

## 2026-10-19 22:02 UTC · [`openai/codex@e64530972398`](https://github.com/openai/codex/commit/e64530972398604464a6aa0d1ace7b9399e9e942)

**Plan types**
- added `Sci`
- added `SciPlus`

**Feature flags**
- changed `transcript_v2` stage: "Deprecated" → "Removed"

**Commits that touched these files**
- [#55387](https://github.com/openai/codex/pull/55387) Add support for Academic Researchers plans (#55387) (2026-10-19 21:43 UTC)
- [#55388](https://github.com/openai/codex/pull/55388) Mark `transcript_v2` as removed (#55388) (2026-10-19 21:44 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/e389b2444c75...e64530972398)

## 2026-10-19 20:48 UTC · [`openai/codex@e389b2444c75`](https://github.com/openai/codex/commit/e389b2444c75cbc92d40b2135ca5db300d076979)

**Feature flags**
- added `subagent_thread_environments` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#55375](https://github.com/openai/codex/pull/55375) Add configured thread environment inheritance for subagents (#55375) (2026-10-19 20:30 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/c953dacb42d2...e389b2444c75)

## 2026-10-19 20:04 UTC · [`openai/codex@c953dacb42d2`](https://github.com/openai/codex/commit/c953dacb42d2773d0ca9cc25a01129bba2ca36a8)

**Feature flags**
- changed `incremental_tools` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"

**Commits that touched these files**
- [#55327](https://github.com/openai/codex/pull/55327) Add configured thread environment inheritance for subagents (#55327) (2026-10-19 17:16 UTC)
- [#55331](https://github.com/openai/codex/pull/55331) Use step environment snapshots for subagent inheritance (#55331) (2026-10-19 17:43 UTC)
- [#55368](https://github.com/openai/codex/pull/55368) Enable incremental tools by default for Responses Lite (#55368) (2026-10-19 20:01 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/8c076942cb70...c953dacb42d2)

## 2026-10-18 02:00 UTC · [`openai/codex@8c076942cb70`](https://github.com/openai/codex/commit/8c076942cb70fba8e5c4732c23f1faabc4aed484)

**Feature flags**
- added `wake_on_agent_messages` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#54961](https://github.com/openai/codex/pull/54961) Allow agent messages to wake idle root sessions behind a feature flag (#54961) (2026-10-18 01:58 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/7b44ac166143...8c076942cb70)

## 2026-10-17 23:50 UTC · [`openai/codex@7b44ac166143`](https://github.com/openai/codex/commit/7b44ac1661433ae3a6f375fde873fa7123c935fe)

**Feature flags**
- added `app_server_websocket_compression` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#54949](https://github.com/openai/codex/pull/54949) Gate app-server WebSocket compression behind a feature flag (#54949) (2026-10-17 23:34 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/5009a99dfc07...7b44ac166143)

## 2026-10-17 00:35 UTC · [`openai/codex@5009a99dfc07`](https://github.com/openai/codex/commit/5009a99dfc07830ddf7464c26f310a2b8532b55d)

**Feature flags**
- added `multi_env_copy_file` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#54741](https://github.com/openai/codex/pull/54741) Gate the file-copy extension behind `multi_env_copy_file` (#54741) (2026-10-17 00:02 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/0df4aa67781a...5009a99dfc07)

## 2026-10-16 17:04 UTC · [`openai/codex@0df4aa67781a`](https://github.com/openai/codex/commit/0df4aa67781ae45a3c97befa4db48b734afe46d9)

**Feature flags**
- added `mcp_tool_list_changed` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#54656](https://github.com/openai/codex/pull/54656) Honor MCP tool-list changes within a turn (#54656) (2026-10-16 16:40 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/bb64b894fd67...0df4aa67781a)

## 2026-10-15 04:05 UTC · [`openai/codex@bb64b894fd67`](https://github.com/openai/codex/commit/bb64b894fd67158be0f874872e6d7bfe717e7368)

**Feature flags**
- changed `realtime_conversation` stage: "Stable" → "Removed"
- changed `worktrees` stage: "Stable" → "Removed"

**Commits that touched these files**
- [#54175](https://github.com/openai/codex/pull/54175) Retire worktree and voice feature flags (#54175) (2026-10-15 03:48 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/160b2b1ef621...bb64b894fd67)

## 2026-10-15 03:28 UTC · [`openai/codex@160b2b1ef621`](https://github.com/openai/codex/commit/160b2b1ef62114eeb41e41e5e3be0000d944b713)

**chatgpt.com / openai.com URLs**
- added `https://gov.chatgpt.com`

[Full diff since the last change](https://github.com/openai/codex/compare/1ffa95ee8a02...160b2b1ef621)

## 2026-10-14 21:27 UTC · [`openai/codex@1ffa95ee8a02`](https://github.com/openai/codex/commit/1ffa95ee8a02ec68f6ccd758998bcb7d4b32bcdb)

**Feature flags**
- changed `stable_environment_tools` stage: "UnderDevelopment" → "Removed"

**Commits that touched these files**
- [#54098](https://github.com/openai/codex/pull/54098) Keep environment tools stable across readiness changes (#54098) (2026-10-14 21:06 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/cf0ed4c60016...1ffa95ee8a02)

## 2026-10-13 18:43 UTC · [`openai/codex@cf0ed4c60016`](https://github.com/openai/codex/commit/cf0ed4c600161fcaa18eeac02b5fc715e1076955)

**Feature flags**
- added `executor_capability_discovery_v2` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#53736](https://github.com/openai/codex/pull/53736) Acquire and cache opt-in executor capability inventories via V2 (#53736) (2026-10-13 18:15 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/6cc7d9cc5c70...cf0ed4c60016)

## 2026-10-13 17:02 UTC · [`openai/codex@6cc7d9cc5c70`](https://github.com/openai/codex/commit/6cc7d9cc5c702c0ca133f7ea48432166e0b880be)

**Feature flags**
- changed `api_key_cyber_access_programs` default_enabled: False → True

**Commits that touched these files**
- [#53717](https://github.com/openai/codex/pull/53717) Enable Cyber access programs for API-key sessions by default (#53717) (2026-10-13 16:57 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/6fbfc352cafb...6cc7d9cc5c70)

## 2026-10-13 15:38 UTC · [`openai/codex@6fbfc352cafb`](https://github.com/openai/codex/commit/6fbfc352cafb50332d62dbdc8720cb5d7fe3b7c7)

**Feature flags**
- changed `cli_daybreak` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"

**Commits that touched these files**
- [#53701](https://github.com/openai/codex/pull/53701) Enable CLI Daybreak by default and enforce background-turn eligibility (#53701) (2026-10-13 15:33 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/669449b02c4b...6fbfc352cafb)

## 2026-10-13 07:51 UTC · [`openai/codex@669449b02c4b`](https://github.com/openai/codex/commit/669449b02c4b58de4bcd22485eb60c98a6e38a54)

**Feature flags**
- added `async_compaction` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#53595](https://github.com/openai/codex/pull/53595) Add async compaction feature configuration (#53595) (2026-10-13 07:32 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/6c0c6759d061...669449b02c4b)

## 2026-10-10 17:34 UTC · [`openai/codex@6c0c6759d061`](https://github.com/openai/codex/commit/6c0c6759d0617d7670826b61aca0a931bbb6db1f)

**Feature flags**
- added `retain_client_tool_outputs` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#52937](https://github.com/openai/codex/pull/52937) Retain client-marked tool outputs across compaction (#52937) (2026-10-10 17:30 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/5ef96ab2785f...6c0c6759d061)

## 2026-10-10 01:47 UTC · [`openai/codex@5ef96ab2785f`](https://github.com/openai/codex/commit/5ef96ab2785f3ecddf279639eff7b1b42c906fa4)

**Feature flags**
- added `output_token_replay` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#52742](https://github.com/openai/codex/pull/52742) Add opt-in output token replay for OpenAI requests (#52742) (2026-10-10 01:25 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/4bad6d78e9b5...5ef96ab2785f)

## 2026-10-09 23:45 UTC · [`openai/codex@4bad6d78e9b5`](https://github.com/openai/codex/commit/4bad6d78e9b50f9fa8bd941f1db012ed491ad2da)

**Feature flags**
- added `code_mode_host_grpc` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#52723](https://github.com/openai/codex/pull/52723) Add opt-in gRPC over stdio for the code-mode host (#52723) (2026-10-09 23:26 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/65b82cdf96f9...4bad6d78e9b5)

## 2026-10-09 18:19 UTC · [`openai/codex@65b82cdf96f9`](https://github.com/openai/codex/commit/65b82cdf96f9d305494bc8c6c8d2404d37709030)

**Feature flags**
- added `subagent_default_context_limits` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#52659](https://github.com/openai/codex/pull/52659) Add an opt-in feature for subagent model context defaults (#52659) (2026-10-09 17:48 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/99aa05341d15...65b82cdf96f9)

## 2026-10-08 22:47 UTC · [`openai/codex@99aa05341d15`](https://github.com/openai/codex/commit/99aa05341d1564cf4ca2b463c83b607ea5d1bb3e)

**Feature flags**
- added `credential_masking` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#52302](https://github.com/openai/codex/pull/52302) Add opt-in credential masking for proxied sandboxed sessions (#52302) (2026-10-08 22:27 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/3b6ab3471a2d...99aa05341d15)

## 2026-10-08 20:19 UTC · [`openai/codex@3b6ab3471a2d`](https://github.com/openai/codex/commit/3b6ab3471a2d4d994c9fad322fca749564bc05e0)

**Feature flags**
- added `guardian_trust_orchestrator_connectors` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#52250](https://github.com/openai/codex/pull/52250) Add opt-in Guardian trust for orchestrator connector identities (#52250) (2026-10-08 20:04 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/cd85a26cae00...3b6ab3471a2d)

## 2026-10-08 16:21 UTC · [`openai/codex@cd85a26cae00`](https://github.com/openai/codex/commit/cd85a26cae00385a0dd9247381ef5d1d7ffe9ef3)

**Feature flags**
- changed `shell_zsh_fork` stage: "UnderDevelopment" → "Removed"
- changed `unified_exec_zsh_fork` default_enabled: True → False

**Commits that touched these files**
- [#52160](https://github.com/openai/codex/pull/52160) Remove the patched zsh shell execution backend (#52160) (2026-10-08 16:19 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/72c959528ee4...cd85a26cae00)

## 2026-10-07 21:47 UTC · [`openai/codex@72c959528ee4`](https://github.com/openai/codex/commit/72c959528ee4ca74abdb8575fbbc4e36960a8c47)

**Feature flags**
- changed `code_mode_interrupt` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"

**Commits that touched these files**
- [#51835](https://github.com/openai/codex/pull/51835) Enable code mode interruption by default (#51835) (2026-10-07 21:28 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/406b0c44460c...72c959528ee4)

## 2026-10-07 19:45 UTC · [`openai/codex@406b0c44460c`](https://github.com/openai/codex/commit/406b0c44460cf71e90c21c7abe6e581add3a6421)

**Feature flags**
- changed `instant_interrupt` default_enabled: False → True

**Commits that touched these files**
- [#51812](https://github.com/openai/codex/pull/51812) Enable instant interrupts by default (#51812) (2026-10-07 19:42 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/95ec46861938...406b0c44460c)

## 2026-10-07 13:48 UTC · [`openai/codex@95ec46861938`](https://github.com/openai/codex/commit/95ec468619386ebb93506ac2091a48e5a558d25c)

**Feature flags**
- added `code_mode_tool_description_first` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#51690](https://github.com/openai/codex/pull/51690) Add a feature flag for Code Mode tool description ordering (#51690) (2026-10-07 13:25 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/162fcb3976e2...95ec46861938)

## 2026-10-06 03:48 UTC · [`openai/codex@162fcb3976e2`](https://github.com/openai/codex/commit/162fcb3976e292fb7492924f7d493fdfce328551)

**Feature flags**
- added `ultrafast_mode` (Stable, on by default)

**Commits that touched these files**
- [#51253](https://github.com/openai/codex/pull/51253) Enforce Fast and Ultra Fast policies independently (#51253) (2026-10-06 03:35 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/4d1579433666...162fcb3976e2)

## 2026-10-06 00:56 UTC · [`openai/codex@4d1579433666`](https://github.com/openai/codex/commit/4d15794336668d6098c0e36eb8e96cbbbfdb1d2d)

**Feature flags**
- added `code_mode_tool_search` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#51209](https://github.com/openai/codex/pull/51209) Add ranked tool discovery to JavaScript code mode (#51209) (2026-10-06 00:36 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/5ad689169645...4d1579433666)

## 2026-10-06 00:29 UTC · [`openai/codex@5ad689169645`](https://github.com/openai/codex/commit/5ad689169645a953ec7380762c4ae596712057ee)

**Feature flags**
- added `cli_daybreak` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#51207](https://github.com/openai/codex/pull/51207) Gate CLI Daybreak controls and selection behind an opt-in feature (#51207) (2026-10-06 00:16 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/685270a56a96...5ad689169645)

## 2026-10-05 23:56 UTC · [`openai/codex@685270a56a96`](https://github.com/openai/codex/commit/685270a56a96c76ae5b0853373a19d6ed5bc6fd4)

**Feature flags**
- changed `apply_patch_preserve_line_endings` stage: "UnderDevelopment" → "Removed"

**Commits that touched these files**
- [#51203](https://github.com/openai/codex/pull/51203) Make apply_patch preserve line endings unconditionally (#51203) (2026-10-05 23:52 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/335c7f8ecab2...685270a56a96)

## 2026-10-04 21:11 UTC · [`openai/codex@335c7f8ecab2`](https://github.com/openai/codex/commit/335c7f8ecab29c4462a553bbf174276d2c67a766)

**Feature flags**
- added `stable_environment_tools` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#50962](https://github.com/openai/codex/pull/50962) Gate stable environment tool exposure behind a feature flag (#50962) (2026-10-04 21:08 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/58ae3ba61186...335c7f8ecab2)

## 2026-10-03 18:42 UTC · [`openai/codex@58ae3ba61186`](https://github.com/openai/codex/commit/58ae3ba61186c39b849a6ebe60e60f4b11690373)

**Feature flags**
- added `code_mode_only_strict_3p_tools` (UnderDevelopment, off by default)

**Commits that touched these files**
- [#50687](https://github.com/openai/codex/pull/50687) Keep third-party tools deferred in strict Code Mode Only (#50687) (2026-10-03 18:15 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/19e554bb7010...58ae3ba61186)

## 2026-10-03 07:16 UTC · [`openai/codex@19e554bb7010`](https://github.com/openai/codex/commit/19e554bb70103b17aa7dca6bbd0dbf1c8b2eddb6)

**Models in the bundled catalog**
- added `gpt-6.1-sol` ("GPT-6.1-Sol", visibility list, context_window 272000)
- changed `gpt-5.5` priority: 12 → 13
- changed `gpt-5.6-luna` priority: 8 → 9
- changed `gpt-5.6-sol` description: "Older coding model for complex work." → "Older generation workhorse model."; priority: 4 → 5
- changed `gpt-5.6-terra` priority: 7 → 8
- changed `gpt-6-astra` priority: 1 → 2
- changed `gpt-6-luna` priority: 3 → 4
- changed `gpt-6-sol` description: "Workhorse model for coding and everyday work." → "Previous generation workhorse model."; priority: 2 → 3
- changed `gpt-daybreak-blue-latest` priority: 10 → 11
- changed `gpt-daybreak-red-latest` priority: 11 → 12

**Feature flags**
- added `api_key_cyber_access_programs` (Stable, off by default)
- added `browser_annotation_api` (Stable, on by default)
- added `guardianv2_decisions_comparison` (UnderDevelopment, off by default)
- added `in_app_voice` (Stable, on by default)
- added `incremental_tools` (UnderDevelopment, off by default)
- added `login_shell_package_path` (Experimental, off by default, "Bundled tools in login shells")
- added `model_catalog_in_context` (UnderDevelopment, off by default)
- added `multi_agent_v2_dynamic_tools` (UnderDevelopment, off by default)
- changed `api_key_model_discovery` default_enabled: False → True; stage: "UnderDevelopment" → "Stable"

**chatgpt.com / openai.com URLs**
- added `https://api.openai.com/v1/decisions`
- added `https://chatgpt.com/settings/usage`
- added `https://learn.chatgpt.com/docs/enterprise/govcloud-configuration`
- removed `https://chatgpt.com/codex/settings/usage`

**Commits that touched these files**
- [#49267](https://github.com/openai/codex/pull/49267) Support remote agent message boards in multi-agent sessions (#49267) (2026-09-29 13:52 UTC)
- [#49318](https://github.com/openai/codex/pull/49318) Add GPT-6.1 Sol as the default catalog model (#49318) (2026-09-29 17:22 UTC)
- [#49339](https://github.com/openai/codex/pull/49339) Add GPT-6.1 Sol to Bedrock catalogs and make it the default (#49339) (2026-09-29 18:50 UTC)
- [#49345](https://github.com/openai/codex/pull/49345) Enable multi-agent V2 and Ultra reasoning on Amazon Bedrock (#49345) (2026-09-29 19:03 UTC)
- [#49403](https://github.com/openai/codex/pull/49403) Add an experimental flag for bundled tools in login shells (#49403) (2026-09-29 23:33 UTC)
- [#49406](https://github.com/openai/codex/pull/49406) Support explicit cyber access programs with OpenAI API keys (#49406) (2026-09-30 00:08 UTC)
- [#49560](https://github.com/openai/codex/pull/49560) Add an opt-in model catalog to multi-agent context (#49560) (2026-09-30 10:03 UTC)
- [#49683](https://github.com/openai/codex/pull/49683) Add a managed feature gate for in-app voice (#49683) (2026-09-30 17:20 UTC)
- [#49784](https://github.com/openai/codex/pull/49784) Add a requirements feature gate for the browser annotation API (#49784) (2026-10-01 00:56 UTC)
- [#49807](https://github.com/openai/codex/pull/49807) Enable API-key model discovery by default (#49807) (2026-10-01 01:38 UTC)
- [#50082](https://github.com/openai/codex/pull/50082) Enable dynamic tool inheritance for fresh V2 subagents (#50082) (2026-10-01 19:45 UTC)
- [#50099](https://github.com/openai/codex/pull/50099) Add opt-in Decisions comparison for Guardian V2 (#50099) (2026-10-01 21:05 UTC)
- [#50464](https://github.com/openai/codex/pull/50464) Add the `incremental_tools` feature flag (#50464) (2026-10-02 23:49 UTC)
- [#50472](https://github.com/openai/codex/pull/50472) Enable Ultrafast service tiers for Amazon Bedrock Astra models (#50472) (2026-10-03 00:31 UTC)

[Full diff since the last change](https://github.com/openai/codex/compare/c248f6d48b97...19e554bb7010)

## 2026-09-29 · baseline at [`openai/codex@c248f6d48b97`](https://github.com/openai/codex/commit/c248f6d48b97eb4a2aa56147a0b11b7d763278b9)

Tracking starts here, on DevDay morning. The snapshot holds 10 catalog models, 154 feature flags, 29 model IDs and 57 chatgpt.com / openai.com URLs.

Already in the code at this point:

- Plan labels `Pro 100`, `Pro 200`, `Pro 500` for `prolite`, `pro`, `promax` ([#49079](https://github.com/openai/codex/pull/49079)), plus `Business Premium` for `SelfServeBusinessProLite`.
- Hidden catalog entries `gpt-daybreak-blue-latest`, `gpt-daybreak-red-latest` (the Daybreak cyber programs) and `codex-auto-review`.
- `gpt-6-astra-wm`, treated the same as `gpt-6-astra` in `codex-rs/tui/src/daybreak.rs`, and nowhere in the catalog.
