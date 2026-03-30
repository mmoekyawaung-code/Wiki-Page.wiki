Welcome to the Wiki-Page wiki!
# 🏛️ moekyawaung-webdevoper · Developer Wiki

> *မိုးကျော်အောင် — Senior Android Developer · Microsoft · Tachileik, Myanmar 🇲🇲*

---

## Table of Contents

1. [About This Account](#about-this-account)
2. [Developer Profile](#developer-profile)
3. [Technical Architecture](#technical-architecture)
4. [Project Documentation](#project-documentation)
5. [GitHub Actions Workflows](#github-actions-workflows)
6. [Coding Standards](#coding-standards)
7. [AI Integration Guide](#ai-integration-guide)
8. [Cybersecurity Practices](#cybersecurity-practices)
9. [Myanmar Developer Notes](#myanmar-developer-notes)
10. [Contact & Collaboration](#contact--collaboration)

---

## About This Account

`moekyawaung-webdevoper` is the **web development & portfolio** GitHub account of **Moe Kyaw Aung (မိုးကျော်အောင်)**, Senior Android Developer at Microsoft based in Tachileik, Myanmar.

This account focuses on:
- 🌐 **Web development** projects, GitHub Pages portfolios
- 📱 **Android project** showcases and open-source contributions
- 🤖 **AI-integrated** applications using the Claude API
- 🇲🇲 **Myanmar community** resources and developer branding
- ⚙️ **CI/CD templates** and DevOps tooling for Android

---

## Developer Profile

### Identity

| Field | Value |
|-------|-------|
| **Name** | Moe Kyaw Aung (မိုးကျော်အောင်) |
| **Role** | Senior Android Developer |
| **Company** | Microsoft |
| **Location** | Tachileik, Myanmar 🇲🇲 |
| **Languages** | Burmese (native), English (fluent) |
| **Time Zone** | UTC+6:30 (Myanmar Standard Time) |

### Technical Identity

Moe Kyaw Aung operates at the intersection of **mobile engineering**, **AI integration**, and **cybersecurity**. His development philosophy centers on:

1. **Clean, maintainable architecture** — MVVM + Clean Architecture with strict separation of concerns
2. **User-first mobile experiences** — Jetpack Compose with Material 3 design
3. **Responsible AI integration** — using Claude API with proper security and data handling
4. **Community contribution** — open-source tools, bilingual documentation, and Myanmar developer advocacy

### Certification Portfolio

Extensive certifications through Google Developers Launchpad via Programming Hub:

- Android Architecture & Advanced Kotlin
- Jetpack Compose & Material Design 3
- Firebase Platform (Firestore, Auth, Storage, Cloud Functions)
- AI/ML Integrations & TensorFlow Lite
- Python Machine Learning & Computer Vision
- Cybersecurity & Ethical Hacking
- REST API Design & Integration
- Web Development (HTML5, CSS3, JavaScript)

---

## Technical Architecture

### Android Stack

```
┌──────────────────────────────────────────────────┐
│                 PRESENTATION LAYER               │
│    Jetpack Compose · ViewModel · StateFlow       │
├──────────────────────────────────────────────────┤
│                   DOMAIN LAYER                   │
│    Use Cases · Repository Interfaces · Models    │
├──────────────────────────────────────────────────┤
│                    DATA LAYER                    │
│  Room DB · Retrofit · Firebase · DataStore       │
├──────────────────────────────────────────────────┤
│                     DI LAYER                     │
│           Hilt · Module · Component              │
└──────────────────────────────────────────────────┘
```

### Key Architectural Decisions

**ViewModel + StateFlow over LiveData**
StateFlow integrates natively with Jetpack Compose's `collectAsState()`, provides lifecycle-safe state, and eliminates observer memory leaks.

**Repository Pattern**
All data access flows through Repository interfaces in the domain layer. This decouples business logic from data sources (Room, Firebase, REST), enabling clean unit testing.

**Use Cases (Interactors)**
Each business operation is a single-responsibility use case class. ViewModels delegate all logic to use cases, keeping them thin.

**Hilt for DI**
Hilt provides compile-time DI validation, reducing runtime crashes. All Android-lifecycle-aware components (Activity, Fragment, ViewModel, WorkManager) use Hilt annotations.

---

## Project Documentation

### MoekyawTranslator

**Repository:** `moekyawaung-webdevoper/MoekyawTranslator`  
**Stack:** Kotlin · Jetpack Compose · Claude API · Room DB · TTS

#### Architecture

```
app/
├── data/
│   ├── api/          # Claude API service (Retrofit)
│   ├── local/        # Room DB (TranslationDao, TranslationEntity)
│   └── repository/   # TranslationRepositoryImpl
├── domain/
│   ├── model/        # Translation, Language
│   ├── repository/   # TranslationRepository interface
│   └── usecase/      # TranslateTextUseCase, GetHistoryUseCase
├── presentation/
│   ├── ui/           # Composable screens
│   ├── viewmodel/    # TranslationViewModel
│   └── state/        # UiState sealed class
└── di/               # Hilt modules
```

#### Supported Languages
| Code | Language | Script |
|------|----------|--------|
| `my` | Myanmar | မြန်မာ |
| `en` | English | Latin |
| `th` | Thai | ไทย |
| `zh` | Chinese | 中文 |
| `ja` | Japanese | 日本語 |
| `ko` | Korean | 한국어 |
| `fr` | French | Latin |
| `de` | German | Latin |

#### API Security Note
> ⚠️ **Never hardcode the Claude API key** in source code. Use `local.properties` + BuildConfig injection, excluded from `.gitignore`. Production apps should proxy through a backend server.

---

### Myanmar Worker Resource Hub

**Repository:** `moekyawaung-webdevoper/thailand-resources-myanmar-workers`  
**Purpose:** Community resource repository for Myanmar nationals working in Thailand

#### Contents
- Thai government department contacts and hotlines
- Royal Thai Embassy (Yangon) and Myanmar Embassy (Bangkok) information
- Worker rights under Thai labor law (bilingual: Myanmar + English)
- Healthcare access for migrant workers
- Legal aid and NGO resources
- Emergency contacts

#### Contributing
This is a community project. Contributions welcome:
1. Fork the repository
2. Add/update resource information with sources
3. Ensure bilingual format (Myanmar + English)
4. Submit a pull request with description

---

### Android CI/CD Pipeline Suite

**Repository:** `moekyawaung-webdevoper/android-cicd-workflows`

#### Workflow Files

| File | Trigger | Purpose |
|------|---------|---------|
| `ci.yml` | Push / PR to `main`, `develop` | Build & unit tests |
| `lint.yml` | Push / PR | Android lint + static analysis |
| `instrumented.yml` | PR to `main` | Emulator instrumented tests |
| `release.yml` | Tag `v*.*.*` | Sign & publish release APK/AAB |
| `dependency-check.yml` | Weekly + manual | Security vulnerability audit |

#### Usage

```yaml
# Copy to .github/workflows/ in your Android project
# Set these repository secrets:
# KEYSTORE_BASE64   - base64-encoded .jks keystore
# KEY_ALIAS         - key alias
# KEY_PASSWORD      - key password
# STORE_PASSWORD    - store password
```

---

## GitHub Actions Workflows

### CI Workflow (`ci.yml`)

```yaml
name: CI Build & Test
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
      - name: Build Debug APK
        run: ./gradlew assembleDebug
      - name: Run Unit Tests
        run: ./gradlew test
      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: debug-apk
          path: app/build/outputs/apk/debug/
```

### Release Workflow (`release.yml`)

Triggered on version tags (`v1.0.0`), this workflow:
1. Builds release AAB with R8 minification
2. Signs with keystore from secrets
3. Creates GitHub Release with APK + AAB artifacts
4. Uploads to Google Play (optional)

---

## Coding Standards

### Kotlin Style Guide

**Naming Conventions**
```kotlin
// Classes: PascalCase
class TranslationViewModel : ViewModel()

// Functions & variables: camelCase
fun translateText(input: String): Flow<UiState>
val currentLanguage: StateFlow<Language>

// Constants: SCREAMING_SNAKE_CASE
const val MAX_HISTORY_ITEMS = 100

// Extension functions: descriptive, reads naturally
fun String.toLanguageCode(): String
```

**Coroutines Pattern**
```kotlin
// ViewModel: use viewModelScope
viewModelScope.launch {
    _uiState.value = UiState.Loading
    translateUseCase(input, language)
        .catch { e -> _uiState.value = UiState.Error(e.message) }
        .collect { result -> _uiState.value = UiState.Success(result) }
}
```

**Compose Best Practices**
```kotlin
// Extract logic from composables
@Composable
fun TranslationScreen(
    uiState: TranslationUiState,        // State as parameter
    onTranslate: (String) -> Unit,       // Events as lambdas
    onLanguageChange: (Language) -> Unit
) {
    // Pure UI only — no ViewModel references in inner composables
}
```

### Git Commit Convention

```
type(scope): short description

Types: feat | fix | refactor | docs | test | ci | chore
Scope: optional module name

Examples:
feat(translator): add Myanmar TTS support
fix(api): handle rate limit errors gracefully
ci: add dependency security audit workflow
docs: update README with API key setup guide
```

### Branch Strategy

```
main          ← production releases only
develop       ← integration branch
feature/*     ← new features
fix/*         ← bug fixes
release/*     ← release preparation
```

---

## AI Integration Guide

### Claude API in Android

#### Setup (Kotlin + Retrofit)

```kotlin
// 1. Add to build.gradle.kts
implementation("com.squareup.retrofit2:retrofit:2.9.0")
implementation("com.squareup.retrofit2:converter-gson:2.9.0")

// 2. API interface
interface ClaudeApiService {
    @POST("v1/messages")
    suspend fun sendMessage(
        @Header("x-api-key") apiKey: String,
        @Header("anthropic-version") version: String = "2023-06-01",
        @Body request: ClaudeRequest
    ): ClaudeResponse
}

// 3. Request model
data class ClaudeRequest(
    val model: String = "claude-sonnet-4-20250514",
    val max_tokens: Int = 1024,
    val messages: List<Message>
)
```

#### Security Checklist
- [ ] API key stored in `local.properties` (git-ignored)
- [ ] API key injected via `BuildConfig` at compile time
- [ ] Production: API key never in APK — use backend proxy
- [ ] Add `android:networkSecurityConfig` for HTTPS enforcement
- [ ] Obfuscate with ProGuard/R8 in release builds

#### Responsible AI Practices

> *"AI's built-in neutral policies matter more than individual user intent."*
> — Moe Kyaw Aung, on AI ethics

1. **Human oversight**: All AI outputs should be reviewable by users before acting
2. **Transparent AI**: Clearly label AI-generated content in the UI
3. **Rate limiting**: Implement client-side throttling to prevent abuse
4. **Input validation**: Sanitize all user inputs before sending to AI APIs
5. **Privacy**: Never send personally identifiable information to external AI APIs without user consent

---

## Cybersecurity Practices

### Android App Security Hardening

**Network Security**
```xml
<!-- res/xml/network_security_config.xml -->
<network-security-config>
    <base-config cleartextTrafficPermitted="false">
        <trust-anchors>
            <certificates src="system"/>
        </trust-anchors>
    </base-config>
</network-security-config>
```

**ProGuard / R8 Rules**
```proguard
# Retrofit
-keepattributes Signature
-keepattributes Exceptions

# Data models
-keep class com.moekyawaung.**.model.** { *; }

# Remove logging in release
-assumenosideeffects class android.util.Log {
    public static *** d(...);
    public static *** v(...);
}
```

**OWASP Mobile Top 10 Checklist**
- [ ] M1: Improper Credential Usage — use EncryptedSharedPreferences
- [ ] M2: Inadequate Supply Chain Security — audit dependencies weekly
- [ ] M3: Insecure Authentication — implement certificate pinning
- [ ] M4: Insufficient Input/Output Validation — validate all inputs
- [ ] M5: Insecure Communication — enforce HTTPS, check certificates
- [ ] M6: Inadequate Privacy Controls — minimize data collection
- [ ] M7: Insufficient Binary Protections — enable R8 full mode
- [ ] M8: Security Misconfiguration — review manifest permissions
- [ ] M9: Insecure Data Storage — never store secrets in plain text
- [ ] M10: Insufficient Cryptography — use Android Keystore

---

## Myanmar Developer Notes

### Burmese Script in Android

**Font Support**
```xml
<!-- strings.xml — Myanmar text renders correctly on Android 7+ -->
<string name="app_name">MoekyawTranslator</string>
<string name="translate_button">ဘာသာပြန်ရန်</string>
<string name="history_title">ဘာသာပြန်မှတ်တမ်း</string>
```

**Myanmar Language Code**
- ISO 639-1: `my`
- Android Locale: `Locale("my", "MM")`
- Unicode block: U+1000–U+109F (Myanmar)

### Community Resources

This account maintains bilingual (Myanmar + English) documentation to support Myanmar developers worldwide. Key resources:

- **thailand-resources-myanmar-workers** — Rights & contacts for 🇲🇲 workers in Thailand
- **myanmar-android-dev-guide** — Android development in Burmese (coming soon)
- **developer-branding-templates** — GitHub profile templates with Myanmar cultural elements

### Cultural Identity in Code

Moe Kyaw Aung deliberately incorporates Myanmar cultural identity into developer branding:

- **Bagan Temple motifs** in SVG artwork and portfolio headers
- **Burmese script** (မြန်မာဘာသာ) in README files and UI strings
- **Bilingual layout** in documentation and community resources
- **Myanmar flag 🇲🇲** displayed with pride in all profile READMEs

---

## Contact & Collaboration

### How to Collaborate

1. **Open an Issue** on any repository for bugs or feature requests
2. **Fork & PR** for direct code contributions
3. **Discussions** tab for community questions and ideas
4. **Email** for professional inquiries and freelance work

### Collaboration Principles

- Clean, documented code in all PRs
- Bilingual (Myanmar + English) documentation preferred for community projects
- Respect for user privacy — no tracking, minimal permissions
- AI ethics: human oversight required for all AI-powered features

### Connect

| Platform | Link |
|----------|------|
| 🌐 Portfolio | [moekyawaung-webdevoper.github.io](https://moekyawaung-webdevoper.github.io) |
| 💼 GitHub | [@moekyawaung-webdevoper](https://github.com/moekyawaung-webdevoper) |
| 💌 LinkedIn | [linkedin.com/in/moekyawaung](https://linkedin.com/in/moekyawaung) |
| 📧 Email | moekyawaung@example.com |

---

<div align="center">

*ကုဒ်ရေးသားမှုဖြင့် ကမ္ဘာကို ချိတ်ဆက်သည်*

**Connecting the world through code · Tachileik, Myanmar 🇲🇲**

---

*Last updated: 2025 · moekyawaung-webdevoper*

</div>
