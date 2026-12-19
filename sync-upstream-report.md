# Upstream sync report

| item | value |
|---|---|
| Fork | `junzilan581/rikkahub-agent` |
| Upstream | `rikkahub/rikkahub@master` |
| Upstream commit | `8263ac23b` (2026-12-18T21:27:31+08:00) |
| Fork master | `9289b7e6e` (2026-12-19T19:02:11+08:00) |
| Merge base | `2689e753a` (2026-09-10T18:17:36+08:00) |
| Commits | fork ahead **641**, behind **403** |

## Default merge

**Conflicts**

Conflicting files: **178**

Conflict types:
```
     12 AA
      3 AU
     19 DU
      2 UA
     13 UD
    129 UU
```

Top directories:
```
    127 app/src
     14 ai/src
      8 (root)
      6 app/schemas
      3 workspace/src
      3 app/baselineprofile
      2 ui/src
      2 highlight/src
      1 web-ui
      1 material3/material-color-utilities
      1 llama-cpp/src
      1 llama-cpp
      1 highlight
      1 gradle/wrapper
      1 gradle
      1 document/src
      1 common/src
      1 app
      1 .github/workflows
      1 .github
      1 .agents/skills
```

## Auto-strategy dry runs

- `-X ours`: still **37** conflicted files
- `-X theirs`: still **37** conflicted files

<details><summary>All conflicting files (178)</summary>

```
.agents/skills/publish-release/SKILL.md
.gitattributes
.github/FUNDING.yml
.github/workflows/daily-build.yml
.gitmodules
AGENTS.md
README.md
README_ZH_CN.md
README_ZH_TW.md
ai/src/main/java/me/rerere/ai/provider/Model.kt
ai/src/main/java/me/rerere/ai/provider/ProviderManager.kt
ai/src/main/java/me/rerere/ai/provider/ProviderSetting.kt
ai/src/main/java/me/rerere/ai/provider/providers/claude/ClaudeProvider.kt
ai/src/main/java/me/rerere/ai/provider/providers/google/GoogleProvider.kt
ai/src/main/java/me/rerere/ai/provider/providers/google/GoogleStreamDecoder.kt
ai/src/main/java/me/rerere/ai/provider/providers/openai/ChatCompletionsAPI.kt
ai/src/main/java/me/rerere/ai/provider/providers/openai/OpenAIProvider.kt
ai/src/main/java/me/rerere/ai/provider/providers/openai/ResponseAPI.kt
ai/src/main/java/me/rerere/ai/ui/UIMessagePart.kt
ai/src/main/java/me/rerere/ai/util/FileEncoder.kt
ai/src/main/java/me/rerere/ai/util/Request.kt
ai/src/test/java/me/rerere/ai/provider/providers/openai/ChatCompletionsRequestMessageTest.kt
ai/src/test/java/me/rerere/ai/provider/providers/openai/ResponseApiRequestMessageTest.kt
app/baselineprofile/build.gradle.kts
app/baselineprofile/src/main/AndroidManifest.xml
app/baselineprofile/src/main/java/me/rerere/baselineprofile/BaselineProfileGenerator.kt
app/build.gradle.kts
app/schemas/me.rerere.rikkahub.data.db.AppDatabase/26.json
app/schemas/me.rerere.rikkahub.data.db.AppDatabase/27.json
app/schemas/me.rerere.rikkahub.data.db.AppDatabase/28.json
app/schemas/me.rerere.rikkahub.data.db.AppDatabase/29.json
app/schemas/me.rerere.rikkahub.data.db.AppDatabase/30.json
app/schemas/me.rerere.rikkahub.data.db.AppDatabase/31.json
app/src/androidTest/java/me/rerere/rikkahub/data/db/migrations/Migration_30_31_Test.kt
app/src/main/AndroidManifest.xml
app/src/main/generated/baselineProfiles/baseline-prof.txt
app/src/main/generated/baselineProfiles/startup-prof.txt
app/src/main/java/me/rerere/rikkahub/RikkaHubApp.kt
app/src/main/java/me/rerere/rikkahub/RouteActivity.kt
app/src/main/java/me/rerere/rikkahub/data/ai/GenerationLoop.kt
app/src/main/java/me/rerere/rikkahub/data/ai/GenerationPrompts.kt
app/src/main/java/me/rerere/rikkahub/data/ai/prompts/CompressPrompt.kt
app/src/main/java/me/rerere/rikkahub/data/ai/tools/ChatToolFactory.kt
app/src/main/java/me/rerere/rikkahub/data/ai/tools/SkillsTools.kt
app/src/main/java/me/rerere/rikkahub/data/ai/tools/WorkspaceTools.kt
app/src/main/java/me/rerere/rikkahub/data/ai/tools/local/AskUserTool.kt
app/src/main/java/me/rerere/rikkahub/data/ai/tools/local/JavascriptTool.kt
app/src/main/java/me/rerere/rikkahub/data/ai/tools/local/LocalToolOption.kt
app/src/main/java/me/rerere/rikkahub/data/ai/tools/local/LocalTools.kt
app/src/main/java/me/rerere/rikkahub/data/ai/transformers/OcrTransformer.kt
app/src/main/java/me/rerere/rikkahub/data/ai/transformers/WorkspaceReminderTransformer.kt
app/src/main/java/me/rerere/rikkahub/data/datastore/DefaultProviders.kt
app/src/main/java/me/rerere/rikkahub/data/datastore/PreferencesStore.kt
app/src/main/java/me/rerere/rikkahub/data/datastore/migration/PreferenceStoreV4Migration.kt
app/src/main/java/me/rerere/rikkahub/data/datastore/migration/PreferenceStoreV5Migration.kt
app/src/main/java/me/rerere/rikkahub/data/datastore/migration/SettingsJsonMigrator.kt
app/src/main/java/me/rerere/rikkahub/data/db/AppDatabase.kt
app/src/main/java/me/rerere/rikkahub/data/db/AppDatabaseFactory.kt
app/src/main/java/me/rerere/rikkahub/data/db/dao/ConversationDAO.kt
app/src/main/java/me/rerere/rikkahub/data/db/entity/ConversationEntity.kt
app/src/main/java/me/rerere/rikkahub/data/db/entity/MemoryFileEntity.kt
app/src/main/java/me/rerere/rikkahub/data/db/fts/MessageFtsManager.kt
app/src/main/java/me/rerere/rikkahub/data/db/migrations/Migration_30_31.kt
app/src/main/java/me/rerere/rikkahub/data/files/FilesManager.kt
app/src/main/java/me/rerere/rikkahub/data/files/SkillManager.kt
app/src/main/java/me/rerere/rikkahub/data/model/Assistant.kt
app/src/main/java/me/rerere/rikkahub/data/remote/HuggingFaceAPI.kt
app/src/main/java/me/rerere/rikkahub/data/remote/HuggingFaceModelSearch.kt
app/src/main/java/me/rerere/rikkahub/data/repository/ConversationRepository.kt
app/src/main/java/me/rerere/rikkahub/data/repository/WorkspaceRepository.kt
app/src/main/java/me/rerere/rikkahub/data/sync/BackupManager.kt
app/src/main/java/me/rerere/rikkahub/data/sync/importer/ChatboxImporter.kt
app/src/main/java/me/rerere/rikkahub/data/sync/importer/CherryStudioProviderImporter.kt
app/src/main/java/me/rerere/rikkahub/di/AppModule.kt
app/src/main/java/me/rerere/rikkahub/di/DataSourceModule.kt
app/src/main/java/me/rerere/rikkahub/di/ViewModelModule.kt
app/src/main/java/me/rerere/rikkahub/service/ChatGenerationForegroundService.kt
app/src/main/java/me/rerere/rikkahub/service/ChatNotificationManager.kt
app/src/main/java/me/rerere/rikkahub/service/ChatService.kt
app/src/main/java/me/rerere/rikkahub/ui/components/ai/AttachmentChips.kt
app/src/main/java/me/rerere/rikkahub/ui/components/ai/ChatInput.kt
app/src/main/java/me/rerere/rikkahub/ui/components/ai/CompressContextDialog.kt
app/src/main/java/me/rerere/rikkahub/ui/components/ai/ExtensionContent.kt
app/src/main/java/me/rerere/rikkahub/ui/components/ai/FilesPicker.kt
app/src/main/java/me/rerere/rikkahub/ui/components/ai/McpPicker.kt
app/src/main/java/me/rerere/rikkahub/ui/components/ai/ModelList.kt
app/src/main/java/me/rerere/rikkahub/ui/components/ai/SearchPicker.kt
app/src/main/java/me/rerere/rikkahub/ui/components/message/ChatMessage.kt
app/src/main/java/me/rerere/rikkahub/ui/components/message/ChatMessageActions.kt
app/src/main/java/me/rerere/rikkahub/ui/components/message/ChatMessageBranch.kt
app/src/main/java/me/rerere/rikkahub/ui/components/message/ChatMessageNerdLine.kt
app/src/main/java/me/rerere/rikkahub/ui/components/message/ChatMessageReasoning.kt
app/src/main/java/me/rerere/rikkahub/ui/components/message/ChatMessageTools.kt
app/src/main/java/me/rerere/rikkahub/ui/components/message/ChatMessageTranslation.kt
app/src/main/java/me/rerere/rikkahub/ui/components/message/tools/BuiltinToolUIs.kt
app/src/main/java/me/rerere/rikkahub/ui/components/message/tools/ToolUI.kt
app/src/main/java/me/rerere/rikkahub/ui/components/richtext/HighlightCodeBlock.kt
app/src/main/java/me/rerere/rikkahub/ui/components/richtext/Markdown.kt
app/src/main/java/me/rerere/rikkahub/ui/components/richtext/MarkdownNew.kt
app/src/main/java/me/rerere/rikkahub/ui/components/richtext/SimpleHtmlBlock.kt
app/src/main/java/me/rerere/rikkahub/ui/components/ui/ChainOfThought.kt
app/src/main/java/me/rerere/rikkahub/ui/components/ui/Emoji.kt
app/src/main/java/me/rerere/rikkahub/ui/components/ui/ErrorCard.kt
app/src/main/java/me/rerere/rikkahub/ui/components/ui/ImagePreviewDialog.kt
app/src/main/java/me/rerere/rikkahub/ui/components/ui/ShareSheet.kt
app/src/main/java/me/rerere/rikkahub/ui/components/ui/TTSController.kt
app/src/main/java/me/rerere/rikkahub/ui/components/ui/UIAvatar.kt
app/src/main/java/me/rerere/rikkahub/ui/components/ui/ViewText.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/assistant/detail/AssistantBasicPage.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/assistant/detail/AssistantDetailVM.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/assistant/detail/AssistantLocalToolPage.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/assistant/detail/AssistantPromptPage.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/backup/tabs/S3Tab.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/backup/tabs/WebDavTab.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatDrawer.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatDrawerVM.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatList.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatPage.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatSizeChecker.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatVM.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ConversationExport.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ConversationList.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/extensions/skills/SkillDetailPage.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/extensions/skills/SkillDetailVM.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/extensions/skills/SkillsPage.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/extensions/skills/SkillsVM.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/extensions/workspace/WorkspaceDetailPage.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/extensions/workspace/WorkspaceDetailVM.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/extensions/workspace/WorkspacePage.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/imggen/ImgGenPage.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/imggen/ImgGenVM.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/setting/SettingAboutPage.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/setting/SettingMcpPage.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/setting/SettingModelPage.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/setting/SettingPage.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/setting/SettingPreferencesGeneralPage.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/setting/SettingProviderDetailPage.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/setting/SettingProviderPage.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/setting/SettingSearchPage.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/setting/SettingVM.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/setting/components/ProviderConfigure.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/stats/StatsPage.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/translator/TranslatorPage.kt
app/src/main/java/me/rerere/rikkahub/ui/pages/webview/WebViewPage.kt
app/src/main/java/me/rerere/rikkahub/utils/CoroutineUtils.kt
app/src/main/java/me/rerere/rikkahub/utils/TimeUtil.kt
app/src/main/java/me/rerere/rikkahub/utils/UpdateChecker.kt
app/src/main/java/me/rerere/rikkahub/web/routes/ConversationRoutes.kt
app/src/main/keepRules/rikkahub.keep
app/src/main/res/values-ar/strings.xml
app/src/main/res/values-ja/strings.xml
app/src/main/res/values-ko-rKR/strings.xml
app/src/main/res/values-ru/strings.xml
app/src/main/res/values-zh-rTW/strings.xml
app/src/main/res/values-zh/strings.xml
app/src/main/res/values/strings.xml
app/src/main/res/values/themes.xml
app/src/test/java/me/rerere/rikkahub/data/ai/transformers/WorkspaceReminderTransformerTest.kt
app/src/test/java/me/rerere/rikkahub/data/skills/SkillManagerSeedDecisionTest.kt
app/src/test/java/me/rerere/rikkahub/service/ChatServiceTest.kt
build.gradle.kts
common/src/main/java/me/rerere/common/js/QuickJSFetch.kt
document/src/main/java/me/rerere/document/PdfParser.kt
gradle/libs.versions.toml
gradle/wrapper/gradle-wrapper.properties
highlight/build.gradle.kts
highlight/src/main/java/me/rerere/highlight/Highlighter.kt
highlight/src/main/java/me/rerere/highlight/languages/lua/Lua.kt
llama-cpp/mock-provider.patch
llama-cpp/src/main/java/me/rerere/baselineprofile/MockOpenAIServer.kt
material3/material-color-utilities/kotlin/LICENSE
settings.gradle.kts
ui/src/main/java/me/rerere/ui/components/Select.kt
ui/src/main/java/me/rerere/ui/table/DataTable.kt
web-ui/CLAUDE.md
workspace/src/main/java/me/rerere/workspace/ProotShellRunner.kt
workspace/src/main/java/me/rerere/workspace/WorkspaceManager.kt
workspace/src/main/java/me/rerere/workspace/WorkspaceShellRunner.kt
```

</details>

## Merge output (default)

```
```
