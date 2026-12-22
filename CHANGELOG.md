# Changelog

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

### [0.8.2](https://github.com/AuthApex/authapex-hub/compare/v0.8.1...v0.8.2) (2026-12-22)


### Bug Fixes

* add logging for errors in mongodb ([3161a97](https://github.com/AuthApex/authapex-hub/commit/3161a97f7b7e118da8dae2352d8458531f07b923))

### [0.8.1](https://github.com/AuthApex/authapex-hub/compare/v0.8.0...v0.8.1) (2026-10-25)


### Bug Fixes

* closing user filter dialog ([b64bebd](https://github.com/AuthApex/authapex-hub/commit/b64bebd0c84b112117fdf401bac9dc76664b79c1))

## [0.8.0](https://github.com/AuthApex/authapex-hub/compare/v0.7.5...v0.8.0) (2026-10-24)


### Features

* add users filtration ([c015a99](https://github.com/AuthApex/authapex-hub/commit/c015a998ab39c3da05a224f762e5e04e1fc093b7))

### [0.7.5](https://github.com/AuthApex/authapex-hub/compare/v0.7.4...v0.7.5) (2026-10-01)


### Bug Fixes

* clear session if expired ([aef6d6e](https://github.com/AuthApex/authapex-hub/commit/aef6d6e3e72043d8a4c586a979a9e7bef1c4bccd))
* remove max age params ([033aff5](https://github.com/AuthApex/authapex-hub/commit/033aff5fb7dd6f4933017d9eeb4ca297d2a1919e))

### [0.7.4](https://github.com/AuthApex/authapex-hub/compare/v0.7.3...v0.7.4) (2026-10-01)


### Features

* remove logout ([62e301f](https://github.com/AuthApex/authapex-hub/commit/62e301f95ae73bea19e656247a6eb35d11488a1e))


### Bug Fixes

* display of redirectUrl ([bf4ef77](https://github.com/AuthApex/authapex-hub/commit/bf4ef7721284f9be59789dcb4e4dedde3629f6b6))
* lint and audit ([65dd90b](https://github.com/AuthApex/authapex-hub/commit/65dd90b8132f3245847e2ef4eea375f7b7538bf1))

### [0.7.3](https://github.com/AuthApex/authapex-hub/compare/v0.7.2...v0.7.3) (2026-10-01)


### Features

* add logout request ([748511e](https://github.com/AuthApex/authapex-hub/commit/748511e39d23ae48a98dabc4dc0009ed4fb645b0))
* add option to change email to non-google accounts ([e068443](https://github.com/AuthApex/authapex-hub/commit/e0684432899ecfc249886deecf8f6041dc9bb09e))


### Bug Fixes

* add useTransition for async redirect operations ([4cb4f6b](https://github.com/AuthApex/authapex-hub/commit/4cb4f6b7614594c9646eb1a6b278b9bd468eb067))
* google login redirect ([89ad055](https://github.com/AuthApex/authapex-hub/commit/89ad0553e1fde075bc8f5759a44456ac12edd900))
* high security updates ([11b666e](https://github.com/AuthApex/authapex-hub/commit/11b666ed2866288f1360ddfd0ad0cd284df5a455))
* medium security updates ([b8a3eb6](https://github.com/AuthApex/authapex-hub/commit/b8a3eb61f511ac90ac5e3b8133dd7fb7f063f006))
* pipeline coolify deploy request ([be547fa](https://github.com/AuthApex/authapex-hub/commit/be547fabd808a65a402bf86c4d4fd9650ce6d19b))

### [0.7.2](https://github.com/AuthApex/authapex-hub/compare/v0.7.1...v0.7.2) (2026-09-29)


### Bug Fixes

* remove oidc logout logic ([12efb6c](https://github.com/AuthApex/authapex-hub/commit/12efb6cdceddcfd9acd7595afe96f419910c7bda))

### [0.7.1](https://github.com/AuthApex/authapex-hub/compare/v0.7.0...v0.7.1) (2026-09-29)


### Bug Fixes

* add oidc error logging ([ad33062](https://github.com/AuthApex/authapex-hub/commit/ad3306293d0420c223321e26c9acdbda6886e699))

## [0.7.0](https://github.com/AuthApex/authapex-hub/compare/v0.6.5...v0.7.0) (2026-09-29)


### Features

* add OpenID Connect (OIDC) support ([367fe8d](https://github.com/AuthApex/authapex-hub/commit/367fe8d7473ad7908e75e3f1d163441221123070))

### [0.6.5](https://github.com/AuthApex/authapex-hub/compare/v0.6.4...v0.6.5) (2026-05-24)


### Bug Fixes

* adjust gap and group SelectInputs for better layout in AdminUsersFilter ([34fe8b0](https://github.com/AuthApex/authapex-hub/commit/34fe8b0076a380e4bf4a2fc5ed3c5191501f2f49))

### [0.6.4](https://github.com/AuthApex/authapex-hub/compare/v0.6.3...v0.6.4) (2026-05-24)


### Bug Fixes

* reorder `usersPerPage` SelectInput for consistent layout in AdminUsersFilter ([b7a3536](https://github.com/AuthApex/authapex-hub/commit/b7a3536c721ac291a5c1d9ed17d997213a6d1978))
* reorder sort options in AdminUsersFilter for consistency ([56ffe49](https://github.com/AuthApex/authapex-hub/commit/56ffe49bd178e19bac2221b9cdf9c8a68345a4a6))

### [0.6.3](https://github.com/AuthApex/authapex-hub/compare/v0.6.2...v0.6.3) (2026-05-24)


### Bug Fixes

* update user list logic to apply query-based filtering on admin users page ([1e18530](https://github.com/AuthApex/authapex-hub/commit/1e18530f62540cb802e285ad1fb2bf07ce1f9e78))

### [0.6.2](https://github.com/AuthApex/authapex-hub/compare/v0.6.1...v0.6.2) (2026-05-24)


### Bug Fixes

* adjust `trans` initialization to prevent unnecessary reassignment in admin users page ([2f9d658](https://github.com/AuthApex/authapex-hub/commit/2f9d6580a69966951e47700865036e4770edf6f0))
* simplify AdminUsersFilter logic and improve `usersPerPage` handling in admin users page ([74025ab](https://github.com/AuthApex/authapex-hub/commit/74025ab59aa84c39948a48be4e70a8f44bbf1fbf))

### [0.6.1](https://github.com/AuthApex/authapex-hub/compare/v0.6.0...v0.6.1) (2026-05-24)


### Features

* enhance admin user management with sorting, pagination, and users-per-page filtering ([73df9e5](https://github.com/AuthApex/authapex-hub/commit/73df9e5f8fb71a3abce597fc06dba6e45559a57b))


### Bug Fixes

* sync usersPerPage value with component state via useEffect ([0088229](https://github.com/AuthApex/authapex-hub/commit/0088229982498374409647122a14f84ecf151d8b))

## [0.6.0](https://github.com/AuthApex/authapex-hub/compare/v0.5.4...v0.6.0) (2026-05-17)


### Features

* add conflict status for app verification and update tooltips, badges, and localization ([0b2e48a](https://github.com/AuthApex/authapex-hub/commit/0b2e48ad85b48aab052c623a2aa0e7e8727bde7f))
* refactor session management to use full session objects and enhance WebSocket handling ([d0dc4ca](https://github.com/AuthApex/authapex-hub/commit/d0dc4cad2f9855f09fda801c845f5c9b11cd35ac))


### Bug Fixes

* refactor consts to initialize services with config objects ([5e603fa](https://github.com/AuthApex/authapex-hub/commit/5e603faadc034006bc28dcecfc8fa4554caff8aa))

### [0.5.4](https://github.com/AuthApex/authapex-hub/compare/v0.5.3...v0.5.4) (2026-05-16)


### Features

* add user search functionality with query-based filtering in admin users page ([7d244ec](https://github.com/AuthApex/authapex-hub/commit/7d244ecc24a6931fc536fc50bc9f70502b38b850))

### [0.5.3](https://github.com/AuthApex/authapex-hub/compare/v0.5.2...v0.5.3) (2026-01-16)


### Features

* add PencilIcon to save button in EditDisplayNameDialog and update button color to secondary ([c43c219](https://github.com/AuthApex/authapex-hub/commit/c43c219e0eab4ee8374da6cf3ec4794bab870566))

### [0.5.2](https://github.com/AuthApex/authapex-hub/compare/v0.5.1...v0.5.2) (2026-01-16)


### Features

* update profile picture handling with conditional button rendering and improved cropping logic ([10d96e3](https://github.com/AuthApex/authapex-hub/commit/10d96e3e6524fce35e746b924ddbb03701fcab5f))


### Bug Fixes

* rename "authorized" to "verified" in app-related localization strings ([f69dcfb](https://github.com/AuthApex/authapex-hub/commit/f69dcfbfc2937ae3715e3f65fba1edd40da5b364))

### [0.5.1](https://github.com/AuthApex/authapex-hub/compare/v0.5.0...v0.5.1) (2026-01-16)


### Bug Fixes

* improve error logging and update file type handling in API routes ([55f8511](https://github.com/AuthApex/authapex-hub/commit/55f85119461495aaa0049a236505a06ed20b638d))

## [0.5.0](https://github.com/AuthApex/authapex-hub/compare/v0.4.6...v0.5.0) (2026-01-16)


### Features

* add image cropping dialog and enhance profile picture upload functionality with cropping logic and new dependencies ([ecc6129](https://github.com/AuthApex/authapex-hub/commit/ecc6129e662c96105856163059bd2e30dbf7d770))
* rename and enhance profile picture-related buttons with improved loading states ([869417b](https://github.com/AuthApex/authapex-hub/commit/869417bd74babc4912bb414e66621b9a28306a3a))

### [0.4.6](https://github.com/AuthApex/authapex-hub/compare/v0.4.5...v0.4.6) (2026-01-16)


### Bug Fixes

* adjust role editing dialog layout and allow empty app selection ([714e9c3](https://github.com/AuthApex/authapex-hub/commit/714e9c3e1d961e197849905ec8442fdc831951e4))
* audit ([47604d0](https://github.com/AuthApex/authapex-hub/commit/47604d09474c5c215bd0d4bac44913268efadc64))

### [0.4.5](https://github.com/AuthApex/authapex-hub/compare/v0.4.4...v0.4.5) (2026-01-16)


### Features

* enhance role editing with verified app selection and role validation logic ([361110f](https://github.com/AuthApex/authapex-hub/commit/361110f0cecd2e640387ab753d98ea5ce6cf3166))


### Bug Fixes

* adjust layout for authorized apps table and use displayName in user breadcrumb ([ce75a09](https://github.com/AuthApex/authapex-hub/commit/ce75a09be55cc21c84c8d1fd5b1b99a5d029dd31))

### [0.4.4](https://github.com/AuthApex/authapex-hub/compare/v0.4.3...v0.4.4) (2026-01-11)

### [0.4.3](https://github.com/AuthApex/authapex-hub/compare/v0.4.2...v0.4.3) (2026-01-11)


### Features

* add health check API route and auto-deploy trigger for Coolify ([9c43ce6](https://github.com/AuthApex/authapex-hub/commit/9c43ce62003a0a47dde118ce301fc6a5a26f61ed))

### [0.4.2](https://github.com/AuthApex/authapex-hub/compare/v0.4.1...v0.4.2) (2025-12-05)


### Bug Fixes

* update dependencies to latest versions in `package.json` and `package-lock.json` ([33386ca](https://github.com/AuthApex/authapex-hub/commit/33386ca67869cbce4270b01afdd2fdfffff8e5e3))

### [0.4.1](https://github.com/AuthApex/authapex-hub/compare/v0.4.0...v0.4.1) (2025-11-29)


### Features

* remove `canChangeProfileImage` checks and adjust related logic ([a48dbeb](https://github.com/AuthApex/authapex-hub/commit/a48dbeb68bb6690299c67f31f80b9381d2db5b6e))

## [0.4.0](https://github.com/AuthApex/authapex-hub/compare/v0.3.11...v0.4.0) (2025-11-29)


### Features

* add user session handling and improve app authorization logic ([e397554](https://github.com/AuthApex/authapex-hub/commit/e397554185270d38fe074dd0d8ae174401020e5e))


### Bug Fixes

* update session button labels to "Authorized applications" in localization files ([e8859b6](https://github.com/AuthApex/authapex-hub/commit/e8859b61ce55b35603f15d4f82db91bc374e6b49))

### [0.3.11](https://github.com/AuthApex/authapex-hub/compare/v0.3.10...v0.3.11) (2025-10-10)


### Bug Fixes

* add `notifySessionDelete` for session removal notifications, adjust `secure` cookie setting, and update `@authapex/core` to v0.2.7 ([a7c4f03](https://github.com/AuthApex/authapex-hub/commit/a7c4f031c1b68777fa6b60fbcb12b19f1172f657))

### [0.3.10](https://github.com/AuthApex/authapex-hub/compare/v0.3.9...v0.3.10) (2025-10-08)


### Bug Fixes

* use default length for `nanoid` in profile route ([51b02d0](https://github.com/AuthApex/authapex-hub/commit/51b02d0ebf48bc9c4162400bc1e12775eb07ecb6))

### [0.3.9](https://github.com/AuthApex/authapex-hub/compare/v0.3.8...v0.3.9) (2025-10-07)


### Bug Fixes

* enhance list styling and expand privacy policy with Google account info and data retention policies ([ea2e9b5](https://github.com/AuthApex/authapex-hub/commit/ea2e9b538aaad5d2b37f0d0b9563326b649ad919))

### [0.3.8](https://github.com/AuthApex/authapex-hub/compare/v0.3.7...v0.3.8) (2025-10-05)


### Bug Fixes

* paginate users with proper limit and isLast flag in admin panel ([b6f8684](https://github.com/AuthApex/authapex-hub/commit/b6f8684d45d316def941b84dd10d32ce8caf9a89))

### [0.3.7](https://github.com/AuthApex/authapex-hub/compare/v0.3.6...v0.3.7) (2025-10-05)


### Bug Fixes

* convert session URLs to clickable links in session table ([4969aab](https://github.com/AuthApex/authapex-hub/commit/4969aabe434fe1ac8bfbe9b2c9887b76f943454a))

### [0.3.6](https://github.com/AuthApex/authapex-hub/compare/v0.3.5...v0.3.6) (2025-10-05)


### Bug Fixes

* improve table layouts and spacing in admin and session views ([20562e1](https://github.com/AuthApex/authapex-hub/commit/20562e18ac0d6b1a552d0e1e1ac7a43eae22af41))

### [0.3.5](https://github.com/AuthApex/authapex-hub/compare/v0.3.4...v0.3.5) (2025-10-05)


### Bug Fixes

* adjust `sameSite` setting to `lax` in session cookie configuration ([252b2ca](https://github.com/AuthApex/authapex-hub/commit/252b2cadde5d86f6d4f5d387ac8bf261738c3461))

### [0.3.4](https://github.com/AuthApex/authapex-hub/compare/v0.3.3...v0.3.4) (2025-10-05)


### Bug Fixes

* add redirect for authenticated users on `/signin` and `/signup` pages ([49cf198](https://github.com/AuthApex/authapex-hub/commit/49cf1983b14b21d4c3a34c5ea24d7653660f2978))

### [0.3.3](https://github.com/AuthApex/authapex-hub/compare/v0.3.2...v0.3.3) (2025-10-04)


### Bug Fixes

* simplify user session verification logic in `mongodb.ts` ([0928d4a](https://github.com/AuthApex/authapex-hub/commit/0928d4ab4d84d42c8f0a1a20f559b52083a472b5))

### [0.3.2](https://github.com/AuthApex/authapex-hub/compare/v0.3.1...v0.3.2) (2025-10-04)


### Bug Fixes

* handle errors in `notifyUserUpdate` and clean up promise logic ([30099f7](https://github.com/AuthApex/authapex-hub/commit/30099f7fd8cb2045091ef6af931cad73e4156407))
* use `getUserAppSessions` in `notifyUserUpdate` and refine websocket logic ([02c5879](https://github.com/AuthApex/authapex-hub/commit/02c58795659eda7c6e8b6f82951987961d78bae4))

### [0.3.1](https://github.com/AuthApex/authapex-hub/compare/v0.3.0...v0.3.1) (2025-10-04)


### Bug Fixes

* normalize username and email in user creation, adjust session lookup collection ([f7a54e2](https://github.com/AuthApex/authapex-hub/commit/f7a54e24ed22058c744eac02b714edd79d94ac59))

## [0.3.0](https://github.com/AuthApex/authapex-hub/compare/v0.2.1...v0.3.0) (2025-10-04)


### Features

* add pagination to admin users list with `AdminUsersPagination` component and backend handling in `getUsers` ([9cd155c](https://github.com/AuthApex/authapex-hub/commit/9cd155ca6f37fd4e9f5a5e44ad5f166edbe92ad7))
* add websocket notifications for user updates and integrate `websocketEndpoint` handling in authorized apps ([3737895](https://github.com/AuthApex/authapex-hub/commit/373789556ddfe735f6dc21d7b3ad0fe24d7101e8))
* introduce admin panel with authorized apps and users management ([c4f5a64](https://github.com/AuthApex/authapex-hub/commit/c4f5a64655da44a4ee33a37fc13f714f79cc0781))


### Bug Fixes

* correct `notifyUserUpdate` parameter in `auth` actions ([33d253d](https://github.com/AuthApex/authapex-hub/commit/33d253d816015260b2eb16a3767f109ff00e63ab))
* remove unused `VerifiedStatus` enum from `AuthorizeCard` component ([5d39a95](https://github.com/AuthApex/authapex-hub/commit/5d39a95c530337cb93c441ff7acefcf6ec1ba607))

### [0.2.1](https://github.com/AuthApex/authapex-hub/compare/v0.2.0...v0.2.1) (2025-10-03)


### Features

* add user lookup API route and upgrade @authapex/core to v0.2.1 ([150915d](https://github.com/AuthApex/authapex-hub/commit/150915df6d1063541b4ede41d7d62cd4af2c2ebb))

## [0.2.0](https://github.com/AuthApex/authapex-hub/compare/v0.1.3...v0.2.0) (2025-10-03)


### Features

* update profile picture API endpoint in route and action buttons ([5d6b1a3](https://github.com/AuthApex/authapex-hub/commit/5d6b1a3d66a7810011b1632d963f21bb1380ce54))


### Bug Fixes

* adjust app display logic in `AuthorizeCard` to enhance verified name handling ([829e248](https://github.com/AuthApex/authapex-hub/commit/829e248fa5395b3371666b1b09d2c27d2924a114))
* remove unused `app` field from session handling functions and actions ([28aec29](https://github.com/AuthApex/authapex-hub/commit/28aec29891ed149daa621c1cfbea3c4badcc3538))

### [0.1.3](https://github.com/AuthApex/authapex-hub/compare/v0.1.2...v0.1.3) (2025-10-02)


### Features

* add viewport metadata configuration to layout.tsx ([0a48ae3](https://github.com/AuthApex/authapex-hub/commit/0a48ae34a235344a6ecd48e67e1d8ee100a67094))


### Bug Fixes

* adjust role display structure and improve typography usage in Home page ([286ac60](https://github.com/AuthApex/authapex-hub/commit/286ac60d594411e7341f28f4c379feb2164a5035))
* enhance app verification logic and optimize verified app display names ([afa8ff5](https://github.com/AuthApex/authapex-hub/commit/afa8ff5d8b700b4112a0055a72918174aa573f75))
* update localization titles and descriptions to remove 'Hub' from app name ([17aaa83](https://github.com/AuthApex/authapex-hub/commit/17aaa83c4a173e1d5da4631e789b974a94204b2d))
* use constant for app name in session creation ([5f5f86a](https://github.com/AuthApex/authapex-hub/commit/5f5f86a8bd31967d0433b716b1491d1c4f873b30))

### [0.1.2](https://github.com/AuthApex/authapex-hub/compare/v0.1.1...v0.1.2) (2025-10-02)


### Features

* user management, authorization, and profile image functionalities. ([9c123dc](https://github.com/AuthApex/authapex-hub/commit/9c123dca276409caad6331ce5cef7dd7f32f8287))

### 0.1.1 (2025-09-03)


### Bug Fixes

* update localization content and contact information for AuthApex Hub ([84c9d24](https://github.com/AuthApex/authapex-hub/commit/84c9d24b18157b997b7a7169f29c8e075cd2506f))

### 0.1.0 (2025-08-22)

### Features
* Initialize project
