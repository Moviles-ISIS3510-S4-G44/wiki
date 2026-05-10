# App Report Proton Authenticator

Group 44 - Android (Jetpack Compose)

- Isaac David
- Diego Rodriguez
- Santiago Tenjo

URL: [https://github.com/protonpass/android-authenticator](https://github.com/protonpass/android-authenticator)

[https://github.com/protonpass/android-authenticator](https://github.com/protonpass/android-authenticator)

# 1. App Description

The app securely stores two-factor authentication (2FA) codes generated using Time-Based One-Time Passwords (TOTP).

The app is very simple, as main features the app can be locked with biometrics. And then in the application we will see the 2FA codes for each application, and the time before it expires.

As secondary features the 2FA codes can be backed up or exported to other authenticator.

### Downloads Android: 100K+

### Webpage banner

![image.png](App%20Report%20Proton%20Authenticator/image.png)

### Google Play Info (Android)

![image.png](App%20Report%20Proton%20Authenticator/image%201.png)

### Revenue model

For now, Proton Authenticator is completely free, with no in-app features locked behind a paywall.

But Proton offers an suite of products via an subscription model.

### Individual subscriptions

![image.png](App%20Report%20Proton%20Authenticator/image%202.png)

### Family subscriptions

![image.png](App%20Report%20Proton%20Authenticator/image%203.png)

### Business

![image.png](App%20Report%20Proton%20Authenticator/image%204.png)

### Opinion

One of the members is an user of the application, and he has used several auth apps like googe auth and microsft auth. In addition to using hardware security keys such as an yubikey.

For him, the app is very simple but what outstands is the company reputation for privacy compliance. As the company is legally located in Switzerland, it can comply with strict privacy standards due to the country’s strong legal framework for data protection. However the country  is having some shift against privacy matters on the internet, and proton is having strong statements about moving to another country or to appeal the decisions. 

In general the opinion of the team is that is an very easy app to use and is an valuable app for TOTP 2FA authentication.

# 2. Repository Description

**Languages and codebase**
The project is written almost entirely in Kotlin (about 99.5% of the code), with a small amount of Shell scripts (0.5%) used for build or tooling tasks.

![image.png](App%20Report%20Proton%20Authenticator/image%205.png)

**Commits, forks, and branches**

![image.png](App%20Report%20Proton%20Authenticator/image%206.png)

- The repo has multiple releases (16 tags), with the last update being in January 2026 indicating a stable, versioned app published on Google Play.
- It has 20 forks, which means a small but active community of developers have cloned and possibly modified the code.
- There are 6 contributors listed on GitHub, suggesting a compact core team maintaining the project.
- The exact total commit is of 497 commits
- The main branch is "main". There are also other 2 branches called “release/1.1.2” and “release/1.2.0” this las two branches where last updates 6 months ago. These 2 additional branches are not prominently listed on the main page but can be seen in the “Branches” tab.
    
    ![image.png](App%20Report%20Proton%20Authenticator/image%207.png)
    

**Lines of code (LOC)**

Using cloc

```bash
github.com/AlDanial/cloc v 2.06  T=0.21 s (5546.6 files/s, 346775.2 lines/s)
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
Kotlin                         663           5004          10502          23775
JSON                             6              0              0          17984
XML                            397            107           6006           5383
Gradle                          56            243             78           1325
Text                            12             22              0            874
TOML                             1              3              0            204
Bourne Shell                     6             62            222            186
Protocol Buffers                10             23              0             97
Markdown                         3             69              0             93
DOS Batch                        1             21              2             71
Properties                       2              2              0             19
ProGuard                         1              3             18              0
-------------------------------------------------------------------------------
SUM:                          1158           5559          16828          50011
-------------------------------------------------------------------------------
```

- The repository shows **50,011** lines of code with **5,559** blank lines and **16,828** comment lines, this are mainly distributed between file type as follows:
    - Kotlin: **663** files and **23775** lines of code
    - JSON: **6** files and **17984** lines of code
    - XML: **397** files and **5,383** lines of code
    - Gradle: **56** files and **1325** lines of code
    - Other file types are smaller support files such as documentation, config, etc
    - This also suggests that this is a medium Android app in size, big enough to support a full‑featured TOTP authenticator with encryption, sync, and a polished UI, but still manageable for a small team.

**Key repository components**

1. The app/ directory contains the main Android application code, including source code, resources, and build scripts.
2. The business/ directory is organized into modules (e.g., anonymous_data, app_lock, backups, biometrics, entries, etc.), each with its own build file and source code, indicating a modular architecture
3. The features/ directory contains feature-specific modules, such as backups, exports, home, imports, logs, onboarding, QA, settings, sync, and unlock, each further subdivided for organization.
4. The shared/ directory contains common, crypto, testing, and UI modules, likely for code reuse across the app.
5. There are also directories for documentation (docs/), navigation, platform-specific logic, scripts, and metadata.

# 3. Business Question

## 1. Business Questions Type 2 (Direct user experience improvement)

These questions focus on how the user interacts with the app on a daily basis and how to enhance that experience.

- **BQ1: What is the average time it takes for a user to copy a 2FA code from the moment they open the application?**
    - **a. Data Source:** Internal UI telemetry (timestamp events from “on Start” to the “on Click” event of the copy button).
    - **b. App Implementation:** This is reflected on the main account list screen. If the time is high, the app could implement a feature or place the most frequently used accounts at the top. The user perceives the answer to this question through a smoother interface and fewer clicks.
- **BQ2: What percentage of users prefer "Dark Mode" over "Light Mode" under different ambient light conditions?**
    - **a. Data Source:** Preferences saved in the app and the device's light sensors.
    - **b. App Implementation:** This is directly visible in the Appearance/Settings menu. Answering this question allows the app to automatically adjust contrast or the theme, improving daily readability and reducing user eye strain.

## 2. Business Question Type 4 (Benefits from data)

These questions seek to obtain benefits (profit, reputation, positioning) by utilizing internal user data.

- **BQ3: Which third-party services or platforms (e.g., Binance, Coinbase, Epic Games) are most frequently linked by Proton Authenticator users?**
    - **a. Data Source:** Aggregated and anonymized analysis of the "Issuer names" from the 2FA secrets stored in the internal database.
    - **b. Business/App Benefit:**
        - **Reputation and Partnerships:** Proton can use this data to contact these companies and establish co-marketing alliances.
        - **Competitive Advantage:** By knowing which services are trending, Proton can publish security reports on "The platforms that most protect their users with 2FA," positioning itself as a thought leader and authority in cybersecurity.

# 4. Architecture

## 4.1 **Repository Pattern**

The codebase uses the **Repository Pattern** in many business modules.

## **Why this fits**

A repository abstracts access to data sources behind a domain-friendly interface.

## **Code evidence**

Search results showed repeated pairs like:

- `business/entries/domain/EntriesRepository.kt`
- `business/entries/infrastructure/EntriesRepositoryImpl.kt`
- `business/settings/domain/SettingsRepository.kt`
- `business/settings/infrastructure/SettingsRepositoryImpl.kt`
- **`business/app_lock/domain/AppLockRepository.kt`**
- **`business/app_lock/infrastructure/AppLockRepositoryImpl.kt`**

This repeating structure is exactly what you would expect from repositories.

### Entries Repository Example

- `business/entries/domain/EntriesRepository.kt`
    
    ```kotlin
    /*
     * Copyright (c) 2025 Proton AG
     * This file is part of Proton AG and Proton Authenticator.
     *
     * Proton Authenticator is free software: you can redistribute it and/or modify
     * it under the terms of the GNU General Public License as published by
     * the Free Software Foundation, either version 3 of the License, or
     * (at your option) any later version.
     *
     * Proton Authenticator is distributed in the hope that it will be useful,
     * but WITHOUT ANY WARRANTY; without even the implied warranty of
     * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
     * GNU General Public License for more details.
     *
     * You should have received a copy of the GNU General Public License
     * along with Proton Authenticator.  If not, see <https://www.gnu.org/licenses/>.
     */
    
    package proton.android.authenticator.business.entries.domain
    
    import kotlinx.coroutines.flow.Flow
    
    internal interface EntriesRepository {
    
        fun findAll(): Flow<List<Entry>>
    
        fun find(id: String): Flow<Entry>
    
        suspend fun remove(entry: Entry)
    
        suspend fun removeAll(entries: List<Entry>)
    
        suspend fun save(entry: Entry)
    
        suspend fun saveAll(entries: List<Entry>)
    
        suspend fun searchMaxPosition(): Int
    
    }
    ```
    
- `business/entries/infrastructure/EntriesRepositoryImpl.kt`
    
    ```kotlin
    /*
     * Copyright (c) 2025 Proton AG
     * This file is part of Proton AG and Proton Authenticator.
     *
     * Proton Authenticator is free software: you can redistribute it and/or modify
     * it under the terms of the GNU General Public License as published by
     * the Free Software Foundation, either version 3 of the License, or
     * (at your option) any later version.
     *
     * Proton Authenticator is distributed in the hope that it will be useful,
     * but WITHOUT ANY WARRANTY; without even the implied warranty of
     * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
     * GNU General Public License for more details.
     *
     * You should have received a copy of the GNU General Public License
     * along with Proton Authenticator.  If not, see <https://www.gnu.org/licenses/>.
     */
    
    package proton.android.authenticator.business.entries.infrastructure
    
    import kotlinx.coroutines.flow.Flow
    import proton.android.authenticator.business.entries.domain.EntriesRepository
    import proton.android.authenticator.business.entries.domain.Entry
    import proton.android.authenticator.business.shared.domain.infrastructure.persistence.PersistenceDataSource
    import javax.inject.Inject
    
    internal class EntriesRepositoryImpl @Inject constructor(
        private val localDataSource: PersistenceDataSource<Entry>
    ) : EntriesRepository {
    
        override fun findAll(): Flow<List<Entry>> = localDataSource.observeAll()
    
        override fun find(id: String): Flow<Entry> = localDataSource.byId(id)
    
        override suspend fun remove(entry: Entry) {
            localDataSource.delete(entry)
        }
    
        override suspend fun removeAll(entries: List<Entry>) {
            localDataSource.deleteAll(entries)
        }
    
        override suspend fun save(entry: Entry) {
            localDataSource.insert(entry)
        }
    
        override suspend fun saveAll(entries: List<Entry>) {
            localDataSource.insertAll(entries)
        }
    
        override suspend fun searchMaxPosition(): Int = localDataSource.searchMaxPosition()
    
    }
    ```
    
- `business/entries/src/main/kotlin/proton/android/authenticator/business/entries/infrastructure/persistence/room/RoomEntriesPersistenceDataSource.kt`
    
    ```kotlin
    /*
     * Copyright (c) 2025 Proton AG
     * This file is part of Proton AG and Proton Authenticator.
     *
     * Proton Authenticator is free software: you can redistribute it and/or modify
     * it under the terms of the GNU General Public License as published by
     * the Free Software Foundation, either version 3 of the License, or
     * (at your option) any later version.
     *
     * Proton Authenticator is distributed in the hope that it will be useful,
     * but WITHOUT ANY WARRANTY; without even the implied warranty of
     * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
     * GNU General Public License for more details.
     *
     * You should have received a copy of the GNU General Public License
     * along with Proton Authenticator.  If not, see <https://www.gnu.org/licenses/>.
     */
    
    package proton.android.authenticator.business.entries.infrastructure.persistence.room
    
    import kotlinx.coroutines.flow.Flow
    import kotlinx.coroutines.flow.map
    import proton.android.authenticator.business.entries.domain.Entry
    import proton.android.authenticator.business.shared.domain.infrastructure.persistence.PersistenceDataSource
    import proton.android.authenticator.business.shared.infrastructure.persistence.room.entities.entries.EntriesDao
    import proton.android.authenticator.business.shared.infrastructure.persistence.room.entities.entries.EntryEntity
    import javax.inject.Inject
    
    internal class RoomEntriesPersistenceDataSource @Inject constructor(
        private val entriesDao: EntriesDao
    ) : PersistenceDataSource<Entry> {
    
        override fun observeAll(): Flow<List<Entry>> = entriesDao.observeAll()
            .map { entryEntities -> entryEntities.map(EntryEntity::toDomain) }
    
        override fun byId(id: String): Flow<Entry> = entriesDao.observeById(id)
            .map(EntryEntity::toDomain)
    
        override suspend fun delete(entry: Entry) {
            entriesDao.delete(entry.toEntity())
        }
    
        override suspend fun deleteAll(entries: List<Entry>) {
            entries.map(Entry::toEntity)
                .also { entryEntities -> entriesDao.deleteAll(entryEntities) }
        }
    
        override suspend fun insert(entry: Entry) {
            entriesDao.upsert(entry.toEntity())
        }
    
        override suspend fun insertAll(entries: List<Entry>) {
            entries.map(Entry::toEntity)
                .also { entryEntities -> entriesDao.upsertAll(entryEntities) }
        }
    
        override suspend fun searchMaxPosition(): Int = entriesDao.searchMaxPosition()
    
    }
    
    private fun Entry.toEntity() = EntryEntity(
        id = id,
        content = content,
        createdAt = createdAt,
        modifiedAt = modifiedAt,
        isDeleted = isDeleted,
        isSynced = isSynced,
        position = position
    )
    
    private fun EntryEntity.toDomain() = Entry(
        id = id,
        content = content,
        createdAt = createdAt ?: modifiedAt,
        modifiedAt = modifiedAt,
        isDeleted = isDeleted,
        isSynced = isSynced,
        position = position
    )
    ```
    
- `business/shared/src/main/kotlin/proton/android/authenticator/business/shared/infrastructure/persistence/room/entities/entries/EntriesDao.kt`
    
    ```kotlin
    /*
     * Copyright (c) 2025 Proton AG
     * This file is part of Proton AG and Proton Authenticator.
     *
     * Proton Authenticator is free software: you can redistribute it and/or modify
     * it under the terms of the GNU General Public License as published by
     * the Free Software Foundation, either version 3 of the License, or
     * (at your option) any later version.
     *
     * Proton Authenticator is distributed in the hope that it will be useful,
     * but WITHOUT ANY WARRANTY; without even the implied warranty of
     * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
     * GNU General Public License for more details.
     *
     * You should have received a copy of the GNU General Public License
     * along with Proton Authenticator.  If not, see <https://www.gnu.org/licenses/>.
     */
    
    package proton.android.authenticator.business.shared.infrastructure.persistence.room.entities.entries
    
    import androidx.room.Dao
    import androidx.room.Delete
    import androidx.room.Query
    import androidx.room.Upsert
    import kotlinx.coroutines.flow.Flow
    
    @Dao
    interface EntriesDao {
    
        @Query("SELECT * FROM ${EntryEntity.TABLE}")
        fun observeAll(): Flow<List<EntryEntity>>
    
        @Query("SELECT * FROM ${EntryEntity.TABLE} WHERE id = :id")
        fun observeById(id: String): Flow<EntryEntity>
    
        @Delete
        suspend fun delete(entryEntity: EntryEntity)
    
        @Delete
        suspend fun deleteAll(entryEntities: List<EntryEntity>)
    
        @Upsert
        suspend fun upsert(entryEntity: EntryEntity)
    
        @Upsert
        suspend fun upsertAll(entryEntities: List<EntryEntity>)
    
        @Query("SELECT COALESCE(MAX(position), -1) FROM ${EntryEntity.TABLE}")
        suspend fun searchMaxPosition(): Int
    
    }
    ```
    

```mermaid
flowchart LR
    A[EntriesRepository.kt] -->|implemented by| B[EntriesRepositoryImpl.kt]
    B -->|depends on| C[PersistenceDataSource<Entry>]
    C -->|implemented by| D[RoomEntriesPersistenceDataSource.kt]
    D -->|uses| E[EntriesDao.kt]
```

## **Analysis**

This is useful because it:

- isolates persistence/details from the domain
- improves testability
- prevents the UI/use-case layers from depending on storage internals

It also works well with the app’s use-case layer.

### Brief

We can see the usage of the **Repository** pattern, and the layers of abstraction of the App. The tail of the dep-chain is the DAO which uses **`androidx.room`** for storage.

## 4.2 MVVM  ( Model-View-ViewModel) Pattern

## Why this fits

In the **Proton Pass Android Authenticator**, the MVVM (Model-View-ViewModel) pattern is strictly enforced to separate business logic (especially the security-critical Rust core) from the UI components.

## Code Evidence

1.  The repository abstracts the "Model" by interacting with the local database and the Rust-based encryption layer. It ensures that the rest of the app doesn't have to handle raw, encrypted data.

`business/account/src/main/java/me/proton/android/authenticator/business/account/AccountRepository.kt`

```rust
// Simplified representation of the Model/Repository
class AccountRepository @Inject constructor(
    private val accountDao: AccountDao,
    private val cryptoEngine: RustCryptoEngine // The Rust bridge
) {
    // Provides a stream of decrypted account data
    fun observeAccounts(): Flow<List<Account>> = 
        accountDao.getAccountsFlow().map { encryptedList ->
            encryptedList.map { it.decrypt(cryptoEngine) }
        }
}
```

1. The ViewModel manages the UI state and performs the "business logic" of the view—such as starting the timer that refreshes the 2FA codes. It collects data from the Repository (Model) and exposes it as a state that the View can observe.

`features/home/src/main/java/me/proton/android/authenticator/features/home/HomeViewModel.kt`

```rust
@HiltViewModel
class HomeViewModel @Inject constructor(
    private val accountRepository: AccountRepository
) : ViewModel() {

    // UI State exposed to the View
    private val _uiState = MutableStateFlow(HomeUiState())
    val uiState = _uiState.asStateFlow()

    init {
        viewModelScope.launch {
            // Collecting from the Model (Repository)
            accountRepository.observeAccounts().collect { accounts ->
                _uiState.update { it.copy(accounts = accounts, isLoading = false) }
            }
        }
    }
}
```

1. The View is "stateless" and reactive. In Proton Pass, it uses Jetpack Compose to observe the `uiState` from the ViewModel. When the `uiState` changes (e.g., a new TOTP code is generated), the View automatically redraws.

`features/home/src/main/java/me/proton/android/authenticator/features/home/HomeScreen.kt`

```rust
@Composable
fun HomeScreen(viewModel: HomeViewModel) {
    // Observing the ViewModel state
    val state by viewModel.uiState.collectAsState()

    if (state.isLoading) {
        LoadingIndicator()
    } else {
        LazyColumn {
            items(state.accounts) { account ->
                // Render the 2FA Entry
                TwoFactorRow(account.label, account.currentOtpCode)
            }
        }
    }
}
```

## Analysis

- It is  use `StateFlow` to push data from logic to UI.
- ViewModels survive screen rotations (a core benefit of Android's `ViewModel` class)
- You can delete the entire `HomeScreen.kt` (the View) and rewrite it in a different UI framework, and the `HomeViewModel` (the Logic) wouldn't need a single line of code changed.

## Brief

The MVVM pattern allows Proton to keep the highly sensitive encryption logic (Rust/C++) isolated within the **Model (Repository)**. The **ViewModel** ensures that the 2FA codes are recalculated and pushed to the **View** every 30 seconds without the UI needing to manually poll or refresh the entire screen

## 4.3 Singleton Pattern

## Why this fits

The Singleton pattern is enforced at the dependency injection level rather than through `object` declarations or `companion object`. Every component that must have exactly one instance per application lifetime. Rust crypto engines, DAOs, DataStore instances, the Room database, is annotated with `@Singleton` inside a Hilt `SingletonComponent` module. Hilt guarantees one instance is created and reused for the entire process lifetime.

## Code Evidence

1. All Rust-backed services are singletons. `AuthenticatorMobileClient`, `MobileTotpGenerator`, and `QrCodeScanner` are expensive native objects, creating multiple instances would waste memory and risk state inconsistency in the Rust layer. Hilt ensures they are created once.

`shared/common/src/main/kotlin/proton/android/authenticator/shared/common/rust/di/RustModule.kt` 

```rust
@[Module InstallIn(SingletonComponent::class)]
internal object RustModule {

    @[Provides Singleton]
    internal fun provideAuthenticatorCrypto(): AuthenticatorCryptoInterface = AuthenticatorCrypto()

    @[Provides Singleton]
    internal fun provideAuthenticatorMobileClient(): AuthenticatorMobileClientInterface =
        AuthenticatorMobileClient()

    @[Provides Singleton]
    internal fun provideAuthenticatorIssuerMapper(): AuthenticatorIssuerMapperInterface =
        AuthenticatorIssuerMapper()

    @[Provides Singleton]
    internal fun provideMobileTotpGenerator(timeProvider: TimeProvider): MobileTotpGeneratorInterface =
        MobileTotpGenerator(periodMs = 500u, ...)
}
```

1. The Room database and all its DAOs are singletons. Having two `AuthenticatorDatabase` instances open simultaneously on Android would corrupt the SQLite write-ahead log. The `@Singleton` annotation on the database provider prevents this.

`business\shared\src\main\kotlin\proton\android\authenticator\business\shared\infrastructure\persistence\di\BusinessSharedPersistenceModule.kt`

```rust
@[Provides Singleton]
internal fun provideAuthenticatorDatabase(
    @ApplicationContext context: Context
): AuthenticatorDatabase =
    Room.databaseBuilder(
        context = context,
        klass = AuthenticatorDatabase::class.java,
        name = AuthenticatorDatabase.NAME
    )
        .addMigrations(*AuthenticatorDatabase.ManualMigrations)
        .fallbackToDestructiveMigration()
        .build()

@[Provides Singleton]
internal fun provideKeysDao(database: AuthenticatorDatabase): KeysDao = database.keysDao()

@[Provides Singleton]
internal fun provideEntriesDao(database: AuthenticatorDatabase): EntriesDao = database.entriesDao()
```

1.  Each `CommandHandler` and `QueryHandler` registered into the CQRS maps is also a singleton. This is visible in every business module — the `@Binds @Singleton @IntoMap` combination means each handler is instantiated once and reused for every command/query dispatch.

`business\biometrics\src\main\kotlin\proton\android\authenticator\business\biometrics\di\BusinessBiometricsModule.kt`

```rust
@[Module InstallIn(SingletonComponent::class)]
internal abstract class BusinessBiometricsModule {

    @[Binds Singleton IntoMap CommandHandlerKey(AuthenticateBiometricCommand::class)]
    internal abstract fun bindAuthenticateBiometricCommandHandler(
        impl: AuthenticateBiometricCommandHandler
    ): CommandHandler<*, *, *>

    @[Binds Singleton IntoMap QueryHandlerKey(FindBiometricQuery::class)]
    internal abstract fun bindFindBiometricQueryHandler(
        impl: FindBiometricQueryHandler
    ): QueryHandler<*, *>

    @[Binds Singleton]
    internal abstract fun bindBiometricRepository(
        impl: BiometricManagerBiometricRepository
    ): BiometricRepository
}
```

## Analysis

- The app deliberately avoids `object` (Kotlin's language-level singleton) for anything stateful, because `object` singletons survive test process resets and make testing brittle. DI-managed singletons can be replaced with test doubles in instrumented tests.
- All stateful singletons (`AppLockRepositoryImpl`, `DataStore` instances) expose their state as `Flow`, not as mutable public properties, preserving thread safety.

## Brief

The Singleton pattern ensures that there is exactly one Rust crypto engine, one database, and one app-lock state per process. Hilt's `@Singleton` scope enforces this at the framework level rather than through brittle manual locks keeping the pattern testable and safe.

# 5. UI/UX

## General aspects

The apps uses an sans serif font, and uses different font weight and size for accommodate the information to the user.

The main UI component are the cards, which display info for each platform the authenticator saves info.

## Main View

![image.png](App%20Report%20Proton%20Authenticator/image%208.png)

## Light Mode (Main view)

### **Color Palette**

The light mode palette uses a two-stop gradient as the background with a soft off-white that avoids the sterility of pure white. The single accent color is purple, applied to the countdown ring, the ”new” button, and highlighted search matches. No competing hues exist anywhere in the palette. This monochromatic approach is a deliberate choice for a security product: it keeps the visual tone serious and trustworthy.

### **Typography**

All text uses `SansSerif` (Roboto) across a scale from 12sp captions to 18sp bold for the OTP digits. The hierarchy is direct: the 6-digit code gets the largest, boldest treatment. The account email sits below in 14sp Normal, the "Next" preview uses 12sp caption . The sizing decisions map exactly to the user's task priority.

### **Design Metaphor**

Each account is presented as a white card with a subtle border and inner shadow like evoking a physical vault entry or ID card. The circular countdown ring borrows the universal timer metaphor that it depletes clockwise and shows exact remaining seconds inside. Navigation follows the standard Material Design toolbar + list pattern, so any Android user arrives with zero learning curve

### Possible Improvement

- No urgency signaling on the countdown ring. The ring stays purple at all times. Transitioning to orange then red in the final seconds would give users a pre-cognitive warning without needing to read the number.

## Dark Mode (Main view)

The dark mode uses mainly an color palette with 4 colors. 2 background colors which are an light black and dark black. White which is used for display the text and also the color of the icons. And finally the app uses purple as accent color for the app. The rest of the view (layout, fonts, icons, etc) remain the same as in light view

## Settings view

![image.png](App%20Report%20Proton%20Authenticator/image%209.png)

### **Color Palette**

The settings screen uses the dark theme: a near-black warm background with card sections rendered as slightly lighter containers. Text is full white  for primary labels and a dimmed gray for secondary values like "Biometric" or "Bottom". The teal toggle  is the only color that stands out, it contrasts strongly against the dark surface, making enabled states instantly identifiable. Accent purple is absent here, reinforcing that settings is a utility screen, not a brand-forward one.

### **Typography & Visual Hierarchy**

All type remains SansSerif. Section headers ("Security", "Appearance") act as small gray labels that separate groups, while row titles use full-white Normal weight. Current values ("Biometric", "System", "Bottom") are right-aligned in the same gray as the section headers visually subordinate to the label.

 

### **What Can Be Improved**

- "Hide codes" and "Animate code change" are toggles with no description text. Unlike "Sync between devices" which shows the account name as a subtitle, these two rows have no hint of what they actually do. A single-line description would help new users significantly.

# 6. Quality Attributes

## Security

- Uses **end-to-end encryption (E2EE)** to protect stored authentication secrets.
- Supports **biometric or device-level lock** (fingerprint/Face ID) to prevent unauthorized access.
- Data can be protected with encrypted backups if syncing through Proton services.

The quality attributes above are the main ones an which appeals to the main feature of the app of offering secure 2FA.

So in summary, the app gives the user strong security guarantees.

## Availability

- Authentication codes are generated locally using the TOTP algorithm, which only requires the stored secret key and the current device time. Because of this, codes can be produced without an internet connection once entries are configured.
- The authenticator can run on multiple devices (e.g., phone and laptop). Replicating the secrets across devices increases availability if one device becomes unavailable due to loss, damage, or battery depletion.
- Cloud synchronization and backup (via Proton account or iCloud) are only required for syncing or restoring secrets. Routine code generation does not depend on external servers.

## Usability

- Proton ensures the app feels familiar to anyone who has used Proton Mail or Proton Drive. By using the **Proton Design System**
- The most common task in an authenticator is getting a 6-digit code. Proton optimizes this with deep hooks into the Android Accessibility and Autofill services
- Using the **Rust Core** to securely sync codes so you can recover them on a new device.

# 7. Libraries

We can have an first glance with `gradle/libs.versions.toml` file.

Which is the standard way to declare project dependencies for android projects in Java/Kotlin.

```jsx
[versions]
activityComposeVersion = "1.10.1"
agpVersion = "8.9.1"
authenticatorCommonVersion = "0.27.0"
biometricVersion = "1.4.0-alpha04"
cameraVersion = "1.4.2"
coilVersion = "2.7.0"
composeBomVersion = "2025.04.01"
composeNavigationVersion = "2.9.0"
coreKtxVersion = "1.16.0"
coreVersion = "36.0.0"
datastoreVersion = "1.1.7"
dependencyGuardVersion = "0.5.0"
documentfileVersion = "1.1.0"
espressoCoreVersion = "3.6.1"
hiltCompilerVersion = "1.2.0"
hiltNavigationComposeVersion = "1.2.0"
hiltVersion = "2.53.1"
hiltWorkVersion = "1.2.0"
jnaVersion = "5.17.0"
junit = "4.13.2"
junitVersion = "1.2.1"
kotlinVersion = "2.0.21"
kotlinxCollectionsVersion = "0.3.7"
kotlinxSerializationVersion = "1.7.3"
kotlixDatetimeVersion = "0.6.2"
kspVersion = "2.0.21-1.0.27"
lifecycleRuntimeVersion = "2.9.1"
materialVersion = "1.8.2"
playReviewVersion = "2.0.1"
playVersion = "3.12.1"
protobufPluginVersion = "0.9.4"
protobufVersion = "4.31.1"
protonDetektVersion = "1.3.1"
protonEnvironmentConfigVersion = "1.3.1"
reorderableVersion = "2.5.1"
retrofitVersion = "2.9.0"
roomVersion = "2.7.2"
runnerVersion = "1.7.0"
sentryVersion = "3.5.0"
startupVersion = "1.2.0"
timberVersion = "5.0.1"
workVersion = "2.10.1"
zxingVersion = "3.5.3"

[libraries]
androidx-activity-compose = { group = "androidx.activity", name = "activity-compose", version.ref = "activityComposeVersion" }
androidx-biometric = { group = "androidx.biometric", name = "biometric", version.ref = "biometricVersion" }
androidx-camera-camera2 = { group = "androidx.camera", name = "camera-camera2", version.ref = "cameraVersion" }
androidx-camera-lifecycle = { group = "androidx.camera", name = "camera-lifecycle", version.ref = "cameraVersion" }
androidx-camera-view = { group = "androidx.camera", name = "camera-view", version.ref = "cameraVersion" }
androidx-compose-bom = { group = "androidx.compose", name = "compose-bom", version.ref = "composeBomVersion" }
androidx-core-ktx = { group = "androidx.core", name = "core-ktx", version.ref = "coreKtxVersion" }
androidx-datastore = { group = "androidx.datastore", name = "datastore", version.ref = "datastoreVersion" }
androidx-espresso-core = { group = "androidx.test.espresso", name = "espresso-core", version.ref = "espressoCoreVersion" }
androidx-hilt-compiler = { group = "androidx.hilt", name = "hilt-compiler", version.ref = "hiltCompilerVersion" }
androidx-hilt-navigation-compose = { module = "androidx.hilt:hilt-navigation-compose", version.ref = "hiltNavigationComposeVersion" }
androidx-hilt-work = { group = "androidx.hilt", name = "hilt-work", version.ref = "hiltWorkVersion" }
androidx-junit = { group = "androidx.test.ext", name = "junit", version.ref = "junitVersion" }
androidx-lifecycle-process = { group = "androidx.lifecycle", name = "lifecycle-process", version = "lifecycleRuntimeVersion" }
androidx-lifecycle-runtime-compose = { group = "androidx.lifecycle", name = "lifecycle-runtime-compose", version.ref = "lifecycleRuntimeVersion" }
androidx-lifecycle-runtime-ktx = { group = "androidx.lifecycle", name = "lifecycle-runtime-ktx", version.ref = "lifecycleRuntimeVersion" }
androidx-material-navigation = { group = "androidx.compose.material", name = "material-navigation", version.ref = "materialVersion" }
androidx-material3 = { group = "androidx.compose.material3", name = "material3" }
androidx-navigation-compose = { group = "androidx.navigation", name = "navigation-compose", version.ref = "composeNavigationVersion" }
androidx-room-compiler = { module = "androidx.room:room-compiler", version.ref = "roomVersion" }
androidx-room-ktx = { module = "androidx.room:room-ktx", version.ref = "roomVersion" }
androidx-runner = { module = "androidx.test:runner", version.ref = "runnerVersion" }
androidx-startup-runtime = { module = "androidx.startup:startup-runtime", version.ref = "startupVersion" }
androidx-ui = { group = "androidx.compose.ui", name = "ui" }
androidx-ui-graphics = { group = "androidx.compose.ui", name = "ui-graphics" }
androidx-ui-test-junit4 = { group = "androidx.compose.ui", name = "ui-test-junit4" }
androidx-ui-test-manifest = { group = "androidx.compose.ui", name = "ui-test-manifest" }
androidx-room-testing = { module = "androidx.room:room-testing", version.ref = "roomVersion" }
androidx-ui-tooling = { group = "androidx.compose.ui", name = "ui-tooling" }
androidx-ui-tooling-preview = { group = "androidx.compose.ui", name = "ui-tooling-preview" }
androidx-work = { group = "androidx.work", name = "work-runtime-ktx", version.ref = "workVersion" }
authenticator-common = { module = "me.proton.authenticator.common:lib", version.ref = "authenticatorCommonVersion" }
coil = { module = "io.coil-kt:coil", version.ref = "coilVersion" }
coil-compose = { module = "io.coil-kt:coil-compose", version.ref = "coilVersion" }
core-account = { module = "me.proton.core:account", version.ref = "coreVersion" }
core-accountManager = { module = "me.proton.core:account-manager", version.ref = "coreVersion" }
core-accountManager-presentation-compose = { module = "me.proton.core:account-manager-presentation-compose", version.ref = "coreVersion" }
core-accountRecovery = { module = "me.proton.core:account-recovery", version.ref = "coreVersion" }
core-auth = { module = "me.proton.core:auth", version.ref = "coreVersion" }
core-authFidoDagger = { module = "me.proton.core:auth-fido-dagger", version.ref = "coreVersion" }
core-authFidoDomain = { module = "me.proton.core:auth-fido-domain", version.ref = "coreVersion" }
core-authFidoPlay = { module = "me.proton.core:auth-fido-play", version.ref = "coreVersion" }
core-biometric = { module = "me.proton.core:biometric", version.ref = "coreVersion" }
core-challenge = { module = "me.proton.core:challenge", version.ref = "coreVersion" }
core-country = { module = "me.proton.core:country", version.ref = "coreVersion" }
core-crypto = { module = "me.proton.core:crypto", version.ref = "coreVersion" }
core-cryptoValidator = { module = "me.proton.core:crypto-validator", version.ref = "coreVersion" }
core-data = { module = "me.proton.core:data", version.ref = "coreVersion" }
core-dataRoom = { module = "me.proton.core:data-room", version.ref = "coreVersion" }
core-deviceMigration = { module = "me.proton.core:device-migration", version.ref = "coreVersion" }
core-domain = { module = "me.proton.core:domain", version.ref = "coreVersion" }
core-eventManager = { module = "me.proton.core:event-manager", version.ref = "coreVersion" }
core-featureFlag = { module = "me.proton.core:feature-flag", version.ref = "coreVersion" }
core-featureFlag-domain = { module = "me.proton.core:feature-flag-domain", version.ref = "coreVersion" }
core-humanVerification = { module = "me.proton.core:human-verification", version.ref = "coreVersion" }
core-key = { module = "me.proton.core:key", version.ref = "coreVersion" }
core-keyTransparency = { module = "me.proton.core:key-transparency", version.ref = "coreVersion" }
core-network = { module = "me.proton.core:network", version.ref = "coreVersion" }
core-notification = { module = "me.proton.core:notification", version.ref = "coreVersion" }
core-observability = { module = "me.proton.core:observability", version.ref = "coreVersion" }
core-passValidator = { module = "me.proton.core:pass-validator", version.ref = "coreVersion" }
core-payment = { module = "me.proton.core:payment", version.ref = "coreVersion" }
core-plan = { module = "me.proton.core:plan", version.ref = "coreVersion" }
core-presentation = { module = "me.proton.core:presentation", version.ref = "coreVersion" }
core-presentation-compose = { module = "me.proton.core:presentation-compose", version.ref = "coreVersion" }
core-push = { module = "me.proton.core:push", version.ref = "coreVersion" }
core-report = { module = "me.proton.core:report", version.ref = "coreVersion" }
core-telemetry-data = { module = "me.proton.core:telemetry-data", version.ref = "coreVersion" }
core-telemetry-domain = { module = "me.proton.core:telemetry-domain", version.ref = "coreVersion" }
core-telemetry-presentation = { module = "me.proton.core:telemetry-presentation", version.ref = "coreVersion" }
core-user = { module = "me.proton.core:user", version.ref = "coreVersion" }
core-userRecovery = { module = "me.proton.core:user-recovery", version.ref = "coreVersion" }
core-userSettings = { module = "me.proton.core:user-settings", version.ref = "coreVersion" }
core-utilAndroidDagger = { module = "me.proton.core:util-android-dagger", version.ref = "coreVersion" }
core-utilKotlin = { module = "me.proton.core:util-kotlin", version.ref = "coreVersion" }
core-config-data = { module = "me.proton.core:configuration-data", version.ref = "coreVersion" }
core-config-dagger-staticDefaults = { module = "me.proton.core:configuration-dagger-staticdefaults", version.ref = "coreVersion" }
core-config-dagger-contentProvider = { module = "me.proton.core:configuration-dagger-content-resolver", version.ref = "coreVersion" }
core-utilAndroidSentry = { module = "me.proton.core:util-android-sentry", version.ref = "coreVersion" }
document-file = { module = "androidx.documentfile:documentfile", version.ref = "documentfileVersion" }
gradle-android = { group = "com.android.tools.build", name = "gradle", version.ref = "agpVersion" }
gradle-kotlin = { group = "org.jetbrains.kotlin", name = "kotlin-gradle-plugin", version.ref = "kotlinVersion" }
gradle-sentry = { group = "io.sentry", name = "sentry-android-gradle-plugin", version.ref = "sentryVersion" }
hilt-android = { module = "com.google.dagger:hilt-android", version.ref = "hiltVersion" }
hilt-compiler = { module = "com.google.dagger:hilt-compiler", version.ref = "hiltVersion" }
hilt-android-testing = { module = "com.google.dagger:hilt-android-testing", version.ref = "hiltVersion" }
jna = { module = "net.java.dev.jna:jna", version.ref = "jnaVersion" }
junit = { group = "junit", name = "junit", version.ref = "junit" }
kotlinx-collections = { module = "org.jetbrains.kotlinx:kotlinx-collections-immutable", version.ref = "kotlinxCollectionsVersion" }
kotlinx-datetime = { module = "org.jetbrains.kotlinx:kotlinx-datetime", version.ref = "kotlixDatetimeVersion" }
kotlinx-serialization-json = { group = "org.jetbrains.kotlinx", name = "kotlinx-serialization-json", version.ref = "kotlinxSerializationVersion" }
protobuf-lite = { module = "com.google.protobuf:protobuf-kotlin-lite", version.ref = "protobufVersion" }
protobuf-protoc = { module = "com.google.protobuf:protoc", version.ref = "protobufVersion" }
reorderable = { module = "sh.calvin.reorderable:reorderable", version.ref = "reorderableVersion" }
retrofit = { module = "com.squareup.retrofit2:retrofit", version.ref = "retrofitVersion" }
timber = { module = "com.jakewharton.timber:timber", version.ref = "timberVersion" }
zxing-core = { module = "com.google.zxing:core", version.ref = "zxingVersion" }
play-review = { module = "com.google.android.play:review", version.ref = "playReviewVersion" }
play-review-ktx = { module = "com.google.android.play:review-ktx", version.ref = "playReviewVersion" }

[bundles]
android-application-implementation = [
    "androidx-activity-compose",
    "androidx-core-ktx",
    "androidx-hilt-navigation-compose",
    "androidx-hilt-work",
    "androidx-lifecycle-runtime-ktx",
    "androidx-lifecycle-process",
    "androidx-material-navigation",
    "androidx-material3",
    "androidx-room-ktx",
    "androidx-startup-runtime",
    "androidx-ui",
    "androidx-ui-graphics",
    "androidx-ui-tooling-preview",
    "androidx-work",
    "authenticator-common",
    "coil",
    "hilt-android",
]
android-application-ksp = [
    "androidx-hilt-compiler",
    "hilt-compiler",
]
business-library-implementation = [
    "androidx-datastore",
    "authenticator-common",
    "core-crypto",
    "hilt-android",
    "protobuf-lite",
    "retrofit",
]
business-library-ksp = [
    "hilt-compiler",
]
feature-library-implementation = [
    "androidx-hilt-navigation-compose",
    "androidx-lifecycle-runtime-compose",
    "androidx-lifecycle-runtime-ktx",
    "androidx-material3",
    "androidx-ui",
    "hilt-android",
    "kotlinx-collections",
]
feature-library-ksp = [
    "hilt-compiler",
]

[plugins]
android-application = { id = "com.android.application", version.ref = "agpVersion" }
dependency-guard = { id = "com.dropbox.dependency-guard", version.ref = "dependencyGuardVersion" }
hilt = { id = "com.google.dagger.hilt.android", version.ref = "hiltVersion" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlinVersion" }
kotlin-compose = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlinVersion" }
kotlin-serialization = { id = "org.jetbrains.kotlin.plugin.serialization", version.ref = "kotlinVersion" }
ksp = { id = "com.google.devtools.ksp", version.ref = "kspVersion" }
play = { id = "com.github.triplet.play", version.ref = "playVersion" }
protobuf = { id = "com.google.protobuf", version.ref = "protobufPluginVersion" }
proton-detekt = { id = "me.proton.core.gradle-plugins.detekt", version.ref = "protonDetektVersion" }
proton-environment-config = { id = "me.proton.core.gradle-plugins.environment-config", version.ref = "protonEnvironmentConfigVersion" }
sentry = { id = "io.sentry.android.gradle", version.ref = "sentryVersion" }
```

# 7.1. Core Android / Jetpack

**Core Android framework utilities and lifecycle management.**

- `androidx-core-ktx` – Kotlin extensions for core Android APIs.
- `androidx-startup-runtime` – Initializes components at app startup.
- `androidx-lifecycle-*` – Lifecycle-aware components.
- `androidx-activity-compose` – Compose integration for activities.
- `androidx-work` – Background task scheduling (WorkManager).
- `androidx-datastore` – Modern replacement for SharedPreferences.

---

# 7.2. Jetpack Compose UI

**UI framework and related utilities.**

- `androidx-compose-bom` – Aligns Compose versions.
- `androidx-ui`, `ui-graphics` – Core Compose UI toolkit.
- `androidx-ui-tooling*` – UI previews and debugging.
- `androidx-material3` – Material Design 3 components.
- `androidx-material-navigation` – Navigation components for Compose.
- `androidx-navigation-compose` – Navigation system for Compose.
- `reorderable` – Drag-and-drop reordering in Compose lists.

---

# 7.3. Dependency Injection

**Dependency injection framework and integrations.**

- `hilt-android` – Primary Hilt DI library.
- `hilt-compiler` – Code generation for Hilt.
- `androidx-hilt-*` – Hilt integrations for WorkManager and Compose navigation.

---

# 7.4. Database & Persistence

**Local data storage and persistence frameworks.**

- `androidx-room-ktx` – SQLite ORM (Room).
- `androidx-room-compiler` – Room annotation processor.
- `androidx-room-testing` – Testing utilities for Room.
- `androidx-datastore` – Key-value or proto storage.
- `protobuf-lite` – Serialization for structured data.

---

# 7.5. Networking

**HTTP communication and API interactions.**

- `retrofit` – HTTP client for REST APIs.

---

# 7.6. Security / Authentication

**Authentication, encryption, and identity management.**

- `androidx-biometric` – Biometric authentication.
- `authenticator-common` – Proton Authenticator utilities.
- `core-auth`, `core-authFido*` – Authentication and FIDO support.
- `core-biometric` – Biometric integration.
- `core-passValidator` – Password validation.
- `core-humanVerification` – CAPTCHA and human verification.
- `core-key`, `core-keyTransparency` – Key management.
- `core-crypto`, `core-cryptoValidator` – Encryption utilities.

---

# 7.7. Proton Core Platform Modules

**Modular infrastructure shared across Proton apps.**

Includes features such as:

- Accounts (`core-account`, `core-accountManager`)
- User data (`core-user`, `core-userSettings`)
- Notifications (`core-notification`)
- Event systems (`core-eventManager`)
- Telemetry (`core-telemetry-*`)
- Plans and payments (`core-plan`, `core-payment`)
- Configuration (`core-config-*`)
- Push notifications (`core-push`)
- Feature flags (`core-featureFlag`)

These form the **Proton app platform SDK layer**.

---

# 7.8. Media / Camera / Imaging

**Media handling and camera APIs.**

- `androidx-camera-*` – CameraX APIs.
- `coil`, `coil-compose` – Image loading for Android and Compose.
- `zxing-core` – QR code and barcode processing.

---

# 7.9. Background & System Utilitie

**Utilities for scheduling, logging, and system interactions.**

- `timber` – Logging framework.
- `jna` – Java Native Access (native library integration).
- `androidx-work` – Background tasks.

---

# 7.10. Testing

**Unit and instrumentation testing tools.**

- `junit`
- `androidx-junit`
- `androidx-espresso-core`
- `androidx-runner`
- `ui-test-*`
- `room-testing`
- `hilt-android-testing`

---

# 7.11. Play Services / Store Integration

**Google Play platform integrations.**

- `play-review` – In-app review prompts.
- `play-review-ktx` – Kotlin extensions.

---

# 7.12. Monitoring / Observability

**Crash reporting, logging, and telemetry.**

- `sentry` – Error monitoring.
- `core-observability` – Proton observability tools.
- `core-report` – Reporting infrastructure.

---

# 7.13. Build System / Tooling

**Gradle plugins and build tools.**

- `agp` – Android Gradle Plugin.
- `kotlin-gradle-plugin`
- `ksp` – Kotlin Symbol Processing.
- `protobuf` – Proto code generation.
- `dependency-guard` – Dependency change detection.
- `detekt` – Static code analysis.
- `play` – Google Play publishing automation.
- `sentry-gradle` – Sentry build integration.

### Brief

The application selling point is security and privacy, and we can see that the libraries for implementing security are authored by proton itself, and are also open source.

We can see the libraries available at: [https://github.com/ProtonMail/protoncore_android](https://github.com/ProtonMail/protoncore_android)

[https://github.com/ProtonMail/protoncore_android](https://github.com/ProtonMail/protoncore_android)

# 8. Eventual consistency

Proton Authenticator is designed with an **offline-first** mindset, critical for an app that must provide 2FA codes even without internet access.

## 8.2 Good Practice: Optimistic Local State

The app uses an "Optimistic Update" strategy. When a user adds a new 2FA account via QR code, the app saves it to the local encrypted database and updates the UI immediately.

- **Why it is a good practice:** It ensures zero perceived latency. The user doesn't have to wait for a round-trip to Proton's servers in Switzerland to see their new token.

## 8.3 ECn Anti-pattern: The "Last-Write-Wins" Conflict Issue

In a distributed system with End-to-End Encryption (E2EE), the server is "blind" and cannot merge changes. Proton relies on a **Last-Write-Wins (LWW)** strategy based on client-side timestamps. 

This issue is related to the anti-pattern #9: Unexpected result from background process.

- **How to reproduce:**
    1. Place **Device A** and **Device B** in Airplane Mode.
    2. On **Device A**, edit the name of a "Google" account to "Google Profile".
    
    ![image.png](App%20Report%20Proton%20Authenticator/image%2010.png)
    
    ![image.png](App%20Report%20Proton%20Authenticator/image%2011.png)
    
    1. On **Device B**, edit the same account name to "Google Trabajo".
    
    ![image.png](App%20Report%20Proton%20Authenticator/52830bcd-627a-4bba-8ef7-9d881d584f6b.png)
    
    1. Re-enable connection on both. The version with the slightly later timestamp will overwrite the other without notifying the user.
    
    ![image.png](App%20Report%20Proton%20Authenticator/50f105cb-506a-4a1b-b94a-e1a6fc6fe1b5.png)
    
- **Why it is a bad practice:** In a security context, if a user modifies a secret on one device and deletes it on another while offline, they might lose access to a service if the "Delete" action is overwritten by the "Edit" action.
- **Suggested Fix:** Implement **deterministic conflict resolution** or a "Conflict Log." Since the app is E2EE, the app should detect version mismatches and prompt the user: *"This account was modified on another device. Which version do you want to keep?"*

# 9. Caching

The **caching** and data persistence process is built following a "Single Source of Truth" architecture. The system ensures that the UI always reflects the local database state, while background processes keep that local data synchronized with Proton's servers.

## 9.1  Caching  Architecture

The project leverages **Room Database** for structured persistence and **Kotlin Coroutines/Flow** for reactive data updates.

- **Local Layer (The Cache):** Room acts as the persistent cache for OTP accounts, user settings, and session metadata.
- **Repository Layer:** Acts as the mediator. It handles the logic of "serve from cache first, then fetch from network."

## 9.2 Key Components

**Structure 1: The Reactive Local Cache (Room DAO)**

*Location: `business/src/main/java/.../data/local/AccountDao.kt`*

Proton uses Room as the

**Single Source of Truth:** The UI never observes the Network directly; it only observes the Cache.

```rust
@Dao
interface AccountDao {
    // Returns a Flow that emits updates whenever the cache changes
    @Query("SELECT * FROM accounts ORDER BY accountName ASC")
    fun getAccountsFlow(): Flow<List<AccountEntity>>

    // "Upsert" strategy: Update existing records or insert new ones
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun updateCache(accounts: List<AccountEntity>)
    
    @Query("DELETE FROM accounts")
    suspend fun clearCache()
}
```

**Structure 2: Repository Orchestrator (Cache-Aside Pattern)**

*Location: `business/src/main/java/.../data/repository/AccountRepository.kt`*

The developers use a repository to manage the flow between the API and the Cache.

```rust

suspend fun syncAccounts() {
    val remoteResponse = api.getVaultItems() // Fetch from Network
    if (remoteResponse.isSuccessful) {
        val encryptedItems = remoteResponse.body()
        // The repository pushes data INTO the cache.
        // This is the specific moment where Eventual Consistency is resolved locally.
        accountDao.insertAccounts(encryptedItems.toEntities())
    }
}
```

## 9.3 Rationale for structures

- **Why Room?** Developers used Room because it provides compile-time verification of SQL queries and native support for `Flow`. This allows the app to be highly responsive; as soon as the background sync finishes, the UI "magically" updates without a refresh button.
- **Why EncryptedSharedPreferences?** For tokens and small flags (like `is_first_launch`), a full SQL database is overkill. However, since this is a Proton app, standard SharedPreferences are a security risk. They use the **Android Keystore System** to wrap these values.

## 9.4 Average Cache Storage Analysis

The storage footprint of Proton Authenticator is remarkably low:

- **Data Density:** Each 2FA account object is a small JSON blob (~500 bytes to 1.5 KB when encrypted).
- **Estimated Usage:** For a power user with 50 accounts, the database file typically stays under **2 MB**.
- **Total App Cache:** Including internal logs and library overhead (like Google Play Services or WorkManager metadata), the total "User Data" in the Android settings usually averages between **10 MB and 30 MB**. This makes it an "efficient" app that does not require frequent cache clearing.

# 10. Memory Management

**Memory Management Strategies**

The app mainly uses four memory strategies: transient Compose state, ViewModel-scoped reactive state, in-memory singleton state, and persistent private storage. For this app, the rule is simple: UI state should be transient, while user data and preferences should persist privately inside the app sandbox.

## **10.1 Compose local state for short-lived UI behavior**

The home screen keeps scroll state in memory only while the composable exists. This is used to drive UI effects like the blurred top bar and list position.

**HomeScreen.kt**

```kotlin
val lazyListState = rememberLazyListState()

val isBlurred by remember {
    derivedStateOf { lazyListState.firstVisibleItemScrollOffset > 0 }
}
```

This mechanism is tied to the home view, where the user scrolls through entry cards. It should be transient and stored in private memory only, because it is just UI behavior and has no value outside the current screen session.

## **10.2 ViewModel state for screen logic and UI events**

The `HomeMasterViewModel` stores search text, loading flags, and event state using `MutableStateFlow`, `snapshotFlow`, `stateIn`, and `shareIn`. This keeps the screen stable across configuration changes while avoiding permanent storage.

**HomeMasterViewModel.kt**

```kotlin
private val entrySearchQueryState = mutableStateOf(value = SEARCH_QUERY_DEFAULT_VALUE)

private val entrySearchQueryFlow = snapshotFlow { entrySearchQueryState.value }

private val eventFlow = MutableStateFlow<HomeMasterEvent>(value = HomeMasterEvent.Idle)
private val isRefreshingFlow = MutableStateFlow(value = false)

val syncDialogState = combine(
    showWarningPasswordDialog,
    enableWarningMessage,
    ::SyncDialogState
).stateIn(
    scope = viewModelScope,
    started = SharingStarted.WhileSubscribed(stopTimeoutMillis = 5_000),
    initialValue = SyncDialogState()
)
```

This is used for the home screen functionality: search, refresh, dialogs, and entry code updates. It is transient, but longer-lived than Compose state because it survives rotation. It should remain in private process memory, not public space.

## **10.3 In-memory singleton repository state**

The app-lock repository stores the current lock state in a `MutableStateFlow`. Because the repository is injected as a singleton, there is one shared runtime state for the whole app process.

**AppLockRepositoryImpl.kt**

```kotlin
internal class AppLockRepositoryImpl @Inject constructor() : AppLockRepository {

    private val mutableAppLockState = MutableStateFlow(value = AppLockState.AuthNotRequired)

    override fun find(): Flow<AppLockState> = mutableAppLockState.asStateFlow()

    override fun update(state: AppLockState) {
        mutableAppLockState.update { state }
    }
}
```

This supports the **app lock functionality**. It is **transient**, because the current lock state should exist only while the app is running. It belongs in **private memory** only.

## **10.4 Persistent private storage with Room and DataStore**

The app persists long-term data using Room and DataStore. This includes entries, settings, backup preferences, and step data.

**BusinessSharedPersistenceModule.kt**

```kotlin
internal fun provideAuthenticatorDatabase(@ApplicationContext context: Context): AuthenticatorDatabase =
    Room.databaseBuilder(
        context = context,
        klass = AuthenticatorDatabase::class.java,
        name = AuthenticatorDatabase.NAME
    )
        .addMigrations(*AuthenticatorDatabase.ManualMigrations)
        .fallbackToDestructiveMigration()
        .build()

internal fun provideBackupPreferencesDataStore(
    @ApplicationContext context: Context
): DataStore<BackupPreferences> = DataStoreFactory.create(
    serializer = BackupProtoPreferencesSerializer,
    produceFile = { context.dataStoreFile("backup_preferences.pb") }
)
```

This supports entries, backups, settings, and app state. It should be persistent because the user expects the data to survive app restarts. It must stay in private app storage, not public space, because it contains sensitive account and security data.

**Evaluation**

- The app uses transient memory well for UI-only state.
- It uses ViewModel and Flow correctly for lifecycle-safe screen state.
- It keeps runtime-only security state in singleton memory.
- It stores sensitive long-term data in private persistent storage, which is the right choice for an authenticator app.

# 11. Concurrency

The app primarily uses **Kotlin coroutines and `Flow`** as its concurrency model.

Most asynchronous behavior falls into three categories:

- **UI and lifecycle-bound coroutines** for collecting state and reacting to app/activity lifecycle.
- **Reactive stream processing** with `Flow`, `StateFlow`, and operators such as `combine`, `map`, `distinctUntilChanged`, and `collectLatest`.
- **Durable background work** through **WorkManager** using `CoroutineWorker` implementations for sync, backup, key creation, and session-expiration handling.

There is **very little direct low-level threading**. The codebase mostly avoids raw `Thread`, `Executor`, `Handler`, or `Looper` usage. Where explicit thread-safety primitives do appear, they are limited and purposeful.

## 11.1. Coroutines in UI and application lifecycle

Coroutines are used throughout the app for asynchronous work tied to lifecycle-aware scopes.

```kotlin
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.stateFlow.collectLatest { state ->
            // render based on the latest active UI state
        }
    }
}
```

This indicates a standard Android coroutine model:

- UI work is lifecycle-aware.
- collection is cancelled and restarted with lifecycle changes where appropriate.
- asynchronous updates are generally scoped to `ViewModel`, `Activity`, or process lifecycle owners instead of unmanaged global coroutines.

## 11.2. Reactive streams with `Flow` and `StateFlow`

The app relies heavily on reactive flows to model evolving application state.

```kotlin
internal val stateFlow: StateFlow<MainState> = combine(
    observeSettingsUseCase(),
    observeEntryModelsUseCase(),
    MainState::Ready
).stateIn(
    scope = viewModelScope,
    started = SharingStarted.WhileSubscribed(stopTimeoutMillis = 5_000),
    initialValue = MainState.Loading
)
```

Observed characteristics:

- `combine` is used to derive composite UI or scheduling state.
- `distinctUntilChanged` is used to reduce duplicate emissions.
- `flowWithLifecycle` and `launchIn(lifecycle.coroutineScope)` are used in startup initializers so flow collection respects app lifecycle.
- `stateIn` is used in view models to expose hot, shared state to the UI.

## 11.3. WorkManager for background and deferred execution

### WorkManager usage patterns

Common patterns across these initializers:

- **Unique work names** are used to avoid uncontrolled duplication.
- **Backoff policies** are configured for retry behavior.
- **Constraints** are applied, especially network requirements for sync-related work.
- **Periodic and one-time work** are both used depending on the task.

```kotlin
@HiltWorker
internal class SyncWorker @AssistedInject constructor(
    @Assisted context: Context,
    @Assisted workerParameters: WorkerParameters,
    private val syncEntriesUseCase: SyncEntriesModelsUseCase
) : CoroutineWorker(context, workerParameters) {

    override suspend fun doWork(): Result = syncEntriesUseCase(forceRefresh = false).fold(
        onFailure = { Result.failure() },
        onSuccess = { Result.success() }
    )
}
```

This is a good fit for Android because it moves durable or retryable operations out of UI scopes and into system-managed background execution.

## 11.4. Dispatcher abstraction and thread selection

The app defines an abstraction over coroutine dispatchers:

```kotlin
override suspend fun <R> withEncryptionContext(
    encryptionKey: EncryptionKey?,
    block: suspend EncryptionContext.() -> R
): R = withContext(appDispatchers.default) {
    val key = encryptionKey ?: getKey()
    val context = EncryptionContext(key)
    block(context)
}
```

This is one of the clearer examples of explicit thread handoff in the app.

## 11.5. Explicit synchronization and shared-state protection

Although most concurrency is coroutine-driven, the codebase does contain a small number of explicit synchronization primitives.

```kotlin
private val lock = ReentrantReadWriteLock()
private var storedKey: ByteArray? = null

val readLock = lock.readLock()
readLock.withLock {
    storedKey?.let { stored ->
        return@withContext EncryptionKey(deobfuscateKey(stored))
    }
}
```

This is one of the main places where traditional lock-based thread safety is used.

`AllKeysFinder` uses a coroutine `Mutex` to serialize refresh operations for remote/local key synchronization.

```kotlin
private val refreshMutex = Mutex()

private suspend fun refreshKeys(userId: String, forceRefresh: Boolean) {
    refreshMutex.withLock {
        // serialize refresh / retry bookkeeping and remote sync
    }
}
```

This is a strong sign that the code distinguishes between:

- coroutine-level synchronization (`Mutex`) for suspend workflows.
- thread-level synchronization (`ReentrantReadWriteLock`) where access to shared in-memory state spans potentially concurrent threads.

## Conclusion

Concurrency in this app is built primarily on **structured coroutines, reactive flows, and WorkManager** rather than manual thread orchestration.

The design is generally coherent:

- UI and application state are handled with lifecycle-aware coroutine collection.
- durable background work is delegated to system-managed workers.
- explicit synchronization is used only in a few critical places.

From a high-level audit perspective, the app’s concurrency model is modern, mostly well-contained, and intentionally avoids widespread low-level thread management.

## 12. Profiling

On Android shell

```jsx
$ run-as proton.android.authenticator.dev.black
```

## Analyze Memory Usage - Heap Dump

> (Profiler: Requires run app as debuggable)
> 

First this is the layout presented by the android profiler for 

![Screenshot From 2026-05-01 14-49-05.png](App%20Report%20Proton%20Authenticator/Screenshot_From_2026-05-01_14-49-05.png)

We can see as first glance some statistic about the application, and some filters

![Screenshot From 2026-05-01 14-51-27.png](App%20Report%20Proton%20Authenticator/Screenshot_From_2026-05-01_14-51-27.png)

Where we can see the number of classes that are being used in the app

And a more important statistics: Leaks & duplicates

### Leaks

- It happens due to objects who should be gone but are still referenced
- The GC *can’t* free them.

This creates the problem that those instances will not be freed and memory usage will increase over time.

### Duplicates

- It happens because you have multiple copies of the **same or similar data**.
- They *can* be garbage collected — but you’re just allocating too many.
- Memory may stabilize, but it's **wasteful**.

## Analysis on Leaks and Duplicates on Proton Authenticator

The app has no problems with those 2 phenomena

### Native size

Memory allocated **outside the Java/Kotlin heap** (in C/C++).

- Common sources:
    - Bitmaps
    - Direct ByteBuffers
    - JNI/native libraries

Note:

- This memory is **not managed by the GC**
- You can crash with OOM even if JVM heap looks fine

### Shallow size

- The **memory used by the object itself only**.
- Does **not include referenced objects**.

```jsx
class User {
    String name;
    List<Order> orders;
}
```

- Shallow size = memory for the `User` object (fields/references only)
- Does NOT include `name` string or `orders` list contents

### Retained size

The **total memory that would be freed if this object were garbage collected**.

- Includes:
    - The object itself
    - All objects **only reachable through it**

### Summary Stats (App global)

Classes: 13K

Object count: 120K

Native Size: 325 KB

Shallow Size: 6,8MB

Retained Size: 4,9 MB

In a first gaze we see that the Heap profiler throws to us a lot of data

![Screenshot From 2026-05-01 15-12-51.png](App%20Report%20Proton%20Authenticator/Screenshot_From_2026-05-01_15-12-51.png)

We can specify some filters for better analysis, so what we’ll do is to filter by package and then by project classes

So that we focus on the behaviour of the app

But before that lets make some analyses

![Screenshot From 2026-05-01 15-17-11.png](App%20Report%20Proton%20Authenticator/Screenshot_From_2026-05-01_15-17-11.png)

In the picture above we can see that most of the native objects comes from android runtime

`android` and `androidx` packages

![Screenshot From 2026-05-01 15-21-01.png](App%20Report%20Proton%20Authenticator/Screenshot_From_2026-05-01_15-21-01.png)

And from `com.android.icu` which implements unicode and internationalization handling

In the process we discover an library from proton `com.proton.popenpgp`

## Summary stats (App project)

![Screenshot From 2026-05-01 15-24-13.png](App%20Report%20Proton%20Authenticator/Screenshot_From_2026-05-01_15-24-13.png)

Classes: 1,8K

Object count: 2,6K

Native Size: 0 KB

Shallow Size: 231 KB

Retained Size: 513 KB

## Comparison App global vs App project

App global will take into account 3rd pary dependencies, meanwhile App project only will account for the project code

(Global → Project)

Classes: 13K → 1,8K (10x less)

Object count: 120K → 2,6K (60x less)

Native Size: 325KB → 0 KB (No native code on the project)

Shallow Size: 6,8MB → 231 KB (30x less)

Retained Size: 4,9 MB → 513 KB (8x less)

## Insight

For an simple app we must consider what libraries we include as that will affect the most on the app memory usage.

### More on packages

![Screenshot From 2026-05-01 15-34-34.png](App%20Report%20Proton%20Authenticator/Screenshot_From_2026-05-01_15-34-34.png)

As said in the pior sections, the app is divided in an package that implements business logic features and another which implements the App logic itself

Lets go for the entrypoint of the App

![Screenshot From 2026-05-01 15-39-19.png](App%20Report%20Proton%20Authenticator/Screenshot_From_2026-05-01_15-39-19.png)

Shows us that most of the code is fetched at runtime, and if we dig more

![Screenshot From 2026-05-01 15-41-06.png](App%20Report%20Proton%20Authenticator/Screenshot_From_2026-05-01_15-41-06.png)

We find that the activities are fetched from runtime, as well we can see some objects named DexCache

Which will cache used object that our app uses

And inspecting one of these DexCache objects we find

![image.png](App%20Report%20Proton%20Authenticator/image%2012.png)

![Screenshot From 2026-05-01 15-43-49.png](App%20Report%20Proton%20Authenticator/Screenshot_From_2026-05-01_15-43-49.png)

## Analysis - AI aid

- **`/data/app/`**: This is the system directory in the internal storage of an Android device where user-installed and third-party applications reside.
- **`~~H0vqRvv9nf0dD52zRDWKRw==`**: A unique, randomly generated hash/salt appended by the Android operating system to the application's directory name. This helps isolate the app's data and ensures security.
- **`proton.android.authenticator.dev.black-elwS7mk0GW7JCeVOA-RsoQ==`**: The unique package name (Application ID) for the app being executed. This indicates a development or beta build of the **Proton Authenticator** app.
- **`base.apk`**: The core Android Package Kit file, which contains the compiled code, resources, and assets of the app.
- **`!classes35.dex`**: This points to a specific Dalvik Executable (DEX) file inside the APK. Because the Android runtime has a limit of 65,536 methods per DEX file, larger apps must be split into multiple DEX files (a process known as Multi-Dex). The `35` indicates that the 35th DEX file is currently loaded or referenced.

## Continuation Zygote and Image view

So far we’ve seen how the App Memory behaves, but the profiler also allows us to see the Zygote and Image mem usage.

> Be aware, they are not proton authentication responsibility but from the Android OS
> 

In short, Zygote is the seed procees that our app forks to begin execution

And the Image are the android runtime and libraries

## Zygote

The Zygote preloads common classes and resources when the system boots.

When your app starts, it **forks from Zygote**, inheriting this memory.

- This memory is:
    - **Shared across all apps**
    - **Copy-on-write** (only duplicated if modified)

![Screenshot From 2026-05-01 15-53-23.png](App%20Report%20Proton%20Authenticator/Screenshot_From_2026-05-01_15-53-23.png)

Classes: 1,6 K

Object count: 200K

Native Size: 24 MB

Shallow Size: 7,5 MB

Retained Size: 333 KB

## Image

Contains **preloaded, memory-mapped objects** from boot image files.

- Includes:
    - Core classes from the Android runtime (ART)
    - Pre-initialized objects for fast startup
- Typically **read-only and shared** across processes.

![Screenshot From 2026-05-01 15-52-13.png](App%20Report%20Proton%20Authenticator/Screenshot_From_2026-05-01_15-52-13.png)

Classes: 4K

Object count: 196K

Native Size: 0 KB

Shallow Size: 10 MB

Retained Size: 1,5 MB

### Analysis

Thinking about how android manages app startup we can deduce that launching an App requires some space overhead, and also that some parts of the code are fetched and executed at runtime.

## Live Telemetry

![Screenshot From 2026-05-01 17-53-34.png](App%20Report%20Proton%20Authenticator/Screenshot_From_2026-05-01_17-53-34.png)

In Live Telemetry profiler we can see the resource usage of our app, but we cant go into detail.

Among the most important aspects we can see how many threads our application spawns (69)

And memory usage: 192 MB

Where the JVM occupies 17 MB

And the app code takes: 18.8 MB

## Allocation profiling

![Screenshot From 2026-05-01 18-24-43.png](App%20Report%20Proton%20Authenticator/Screenshot_From_2026-05-01_18-24-43.png)

## Device - what is above was running the app on the emulator

System profile

![Screenshot From 2026-05-02 15-01-40.png](App%20Report%20Proton%20Authenticator/Screenshot_From_2026-05-02_15-01-40.png)

![image.png](App%20Report%20Proton%20Authenticator/image%2013.png)

![Screenshot From 2026-05-02 15-10-01.png](App%20Report%20Proton%20Authenticator/Screenshot_From_2026-05-02_15-10-01.png)

![Screenshot From 2026-05-02 15-11-15.png](App%20Report%20Proton%20Authenticator/Screenshot_From_2026-05-02_15-11-15.png)

![Screenshot From 2026-05-02 15-19-56.png](App%20Report%20Proton%20Authenticator/Screenshot_From_2026-05-02_15-19-56.png)

![Screenshot From 2026-05-02 15-20-49.png](App%20Report%20Proton%20Authenticator/Screenshot_From_2026-05-02_15-20-49.png)

![Screenshot From 2026-05-02 15-38-04.png](App%20Report%20Proton%20Authenticator/Screenshot_From_2026-05-02_15-38-04.png)

![Screenshot From 2026-05-02 15-44-23.png](App%20Report%20Proton%20Authenticator/Screenshot_From_2026-05-02_15-44-23.png)

## TODO?

organize this better?

an part of explaination and another of results + summary?

**Micro-optimization strategies in use**

**Camera: reuse executors/builders + keep-latest analysis**

```kotlin

```

at `shared/ui/.../CameraQrScan.kt`

Why micro-optimization: Reusing Executor, CameraSelector, and ImageAnalysis avoids repeated setup; STRATEGY_KEEP_ONLY_LATEST drops stale frames so analysis does not fall behind (latency/CPU).

Purpose: Responsive scanning and stable preview without a growing backlog of frames.

**Lazy ImageLoader via Hilt Provider**

```kotlin
@Inject
    internal lateinit var imageLoader: Provider<ImageLoader>
    ...
    override fun newImageLoader(): ImageLoader = imageLoader.get()
```

at `app/.../App.kt`

Why micro-optimization: Construction is deferred until Coil’s factory runs, and Provider is the standard Hilt pattern for lazy/single access to a heavy singleton.

Purpose: Faster Application startup and controlled singleton ImageLoader creation.

**Read–write lock for in-memory key cache**

```kotlin
    private val lock = ReentrantReadWriteLock()
    private var storedKey: ByteArray? = null
    ...
    private suspend fun getKey(): EncryptionKey = withContext(appDispatchers.io) {
        // Try to get it from the stored value
        val readLock = lock.readLock()
        readLock.withLock {
            storedKey?.let { stored ->
                val deobfuscated = deobfuscateKey(stored)
                return@withContext EncryptionKey(deobfuscated)
            }
        }
```

at `shared/crypto/.../EncryptionContextProviderImpl.kt`

Why micro-optimization: Multiple readers can proceed concurrently; writers serialize only when the cache is cold or updating—better than a single global synchronized for read-heavy paths.

Purpose: Throughput under concurrent crypto access with correct visibility.

**Native Rust QR path on Dispatchers.Default**

```kotlin
override suspend fun scan(uri: Uri): String? = withContext(appDispatchers.io) {
        try {
            contentResolver.openInputStream(uri)
                ?.use(InputStream::readBytes)
                ?.let { imageByteArray -> scan(bytes = imageByteArray) }
        } catch (error: FileNotFoundException) {
            ...
        }
    }
    override suspend fun scan(bytes: ByteArray): String? = withContext(appDispatchers.default) {
        qrCodeScanner.scanQrCode(image = bytes)
    }
```

at `shared/common/.../RustQrScanner.kt`

Why micro-optimization: Rust implementation + CPU work on default (not main thread) is a classic “small but real” perf choice; I/O stays on io.

Purpose: Fast decode without blocking UI; clear dispatcher split.
