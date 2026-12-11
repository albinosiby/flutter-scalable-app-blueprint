# Required Flutter Project Structure

Use this structure for new applications and modules. Create only features and backend services required by the approved product. Comments describe responsibilities, not existing implementations.

```
lib/
├── design_system/                   # Centralized design system (single import)
│   ├── design_system.dart           # Barrel export — import this one file
│   ├── tokens/                      # Design tokens
│   │   ├── app_theme.dart           # AppTheme class + shared tokens (borderRadius, padding)
│   │   ├── light_theme.dart         # Light ThemeData (Material 3)
│   │   ├── dark_theme.dart          # Dark ThemeData (Material 3)
│   │   └── spacing.dart             # Spacing constants + BuildContext extensions
│   ├── components/                  # Reusable UI components
│   │   ├── app_bottom_nav_bar.dart   # Shared elevated bottom navigation bar
│   │   ├── app_button.dart          # FilledButton with loading state
│   │   ├── app_text_field.dart      # TextFormField with password toggle
│   │   ├── app_card.dart            # Card with InkWell + padding
│   │   ├── app_empty_state.dart     # Empty state with icon + action
│   │   └── app_error_widget.dart    # Error state with retry button
│   ├── layouts/                     # Responsive layout system
│   │   ├── breakpoints.dart         # ScreenType enum + breakpoints (600/900/1200)
│   │   ├── responsive_builder.dart  # LayoutBuilder-based responsive widget
│   │   └── adaptive_scaffold.dart   # Elevated bottom navigation across viewport sizes
│   ├── feedback/                    # User feedback widgets
│   │   └── app_dialogs.dart         # Confirm, error, loading dialogs + snackbar
│   └── animations/                  # Animation widgets
│       ├── slide_fade_transition.dart
│       └── impulse_animation.dart
├── config/
│   ├── app_config.dart              # Backend toggle (REST / Firebase)
│   └── routes/                      # GoRouter configuration
│       ├── routes.dart              # Route path constants
│       └── routes_config.dart       # GoRouter with shell routes + auth guard
├── constants/
│   ├── app_constants.dart           # App name, timeouts, storage keys
│   ├── api_path.dart                # API endpoint paths
│   └── asset_path.dart             # Asset path constants
├── core/
│   ├── settings/
│   │   └── application_setting.dart # Theme mode, onboarding flag, settings screen
│   └── walk_through/
│       └── walkthrough_1.dart       # 3-page onboarding with animations
├── di/
│   └── injection.dart               # GetIt service registration (backend-conditional)
├── modules/
│   ├── auth/                        # Auth module (reference implementation)
│   │   ├── cubit/                   # AuthCubit + immutable state
│   │   ├── models/                  # User, LoginRequest
│   │   ├── repositories/
│   │   │   ├── auth_repository_interface.dart   # IAuthRepository (abstract)
│   │   │   ├── auth_repository.dart             # RestAuthRepository
│   │   │   └── firebase_auth_repository.dart    # FirebaseAuthRepository
│   │   └── screens/                 # Responsive login screen
│   ├── dashboard/                   # Dashboard module (reference implementation)
│   │   ├── cubit/                   # DashboardCubit + immutable state
│   │   ├── models/                  # DashboardItem, DashboardData
│   │   ├── repositories/
│   │   │   ├── dashboard_repository_interface.dart  # IDashboardRepository (abstract)
│   │   │   ├── dashboard_repositories.dart          # RestDashboardRepository
│   │   │   └── firebase_dashboard_repository.dart   # FirebaseDashboardRepository
│   │   └── screens/                 # Responsive dashboard with grid/list layouts
│   └── showcase/                    # Design system showcase
│       ├── cubit/                   # Showcase state and interactions
│       ├── models/                  # Typed component catalog data
│       ├── repositories/            # Local catalog data access
│       └── screens/
│           └── showcase_screen.dart # Visual catalog of all design system components
├── utils/
│   ├── exceptions/
│   │   └── app_exception.dart       # Shared exception class (backend-agnostic)
│   ├── helpers/
│   │   └── text_helper.dart         # capitalize, truncate, removeHtmlTags
│   ├── mixins/
│   │   └── validation_mixins.dart   # Email, password, phone, required validators
│   └── services/
│       ├── local_storage_service.dart    # SharedPreferences wrapper
│       ├── secure_storage_service.dart   # FlutterSecureStorage wrapper
│       ├── rest_api_service.dart         # Dio client with auth and dio_cache_interceptor
│       ├── native_api_service.dart       # MethodChannel stub
│       ├── platform_service.dart         # Web-safe platform detection
│       └── firebase/                     # Firebase service wrappers
│           ├── firebase_auth_service.dart    # Firebase Auth wrapper
│           ├── firestore_service.dart        # Firestore CRUD wrapper
│           └── firebase_storage_service.dart # Firebase Storage wrapper
└── main.dart                        # Entry point: Firebase/DI init, web URL strategy, Cubit providers
```

Every screen module must have `cubit/`, `models/`, `repositories/`, and `screens/`. Keep `<feature>_cubit.dart` and `<feature>_state.dart` in `cubit/`. Related screens may share models, repository contracts, and a Cubit within their feature. Add `bloc/` only for an explicitly approved BLoC exception. Feature-local reusable UI may live in `widgets/`; shared UI belongs in `design_system/components/`. Centralize routing in `config/routes/`.

Application-facing models in `models/` are backend-neutral and bind screen elements through Cubit state. Keep provider DTOs/mappers, queries, endpoints, adapters, and cache policies under `repositories/`. Generic infrastructure services remain in `utils/services/`; screens and Cubits access them only through repositories. Preserve stable repository contracts so database implementation changes leave the screen and Cubit unchanged.

Use `dio_cache_interceptor` for cacheable Dio HTTP responses and retain page/Cubit state separately. Repository operations own freshness and invalidation; page retention must preserve navigation and scroll state within a bounded lifecycle.

The 900px breakpoint may serve intermediate layout changes; primary navigation uses mobile below 600px, tablet from 600px to below 1200px, and desktop from 1200px.
