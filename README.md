🚛 HeavyNav AI: Smart Navigation for Heavy Vehicles
HeavyNav AI is a specialized, AI-powered navigation solution designed to handle the complex logistics of heavy vehicle transport. By integrating real-time hazard reporting and truck-specific routing constraints, it ensures that professional drivers stay safe and compliant on every journey.

🏗️ Project Structure
The application is built using a clean, modular architecture in Flutter:

📱 Models (lib/models/)
Contains the data blueprints used throughout the app:

hazard_report.dart: Structure for incident and hazard data.

place_model.dart: Details for locations and search results.

truck_profile.dart: Stores vehicle dimensions (height, weight, axle count) to influence routing.

route_request.dart & route_response.dart: Manages the flow of data between the app and navigation APIs.

trip_summary.dart: Data model for post-trip analysis.

🧠 Services (lib/services/)
The business logic layer powered by Provider:

fleet_service.dart: Manages multi-vehicle synchronization.

hazard_service.dart: Orchestrates real-time safety alerts.

map_service.dart: Core mapping and geospatial logic.

voice_service.dart: AI-driven voice feedback for hands-free operation.

profile_service.dart: Handles driver and vehicle preferences.

🎨 Widgets (lib/widgets/)
Reusable UI components for a consistent experience:

Navigation Components: navigation_overlay.dart, route_map.dart, and mock_route_map.dart.

Interactive Elements: animated_button.dart and hazard_report_dialog.dart.

Information Displays: trip_summary_card.dart and place_details_sheet.dart.

🖥️ Screens (lib/screens/)
home_screen.dart: The main landing and map overview.

route_planning_screen.dart: Specialized UI for configuring heavy-vehicle routes.

fleet_dashboard_screen.dart: Management view for overseeing multiple assets.

settings_screen.dart & profile_screen.dart: User and app customization.

🌟 Key Features
Custom Truck Profiling: Input vehicle-specific constraints (e.g., height, weight) to avoid low bridges or weight-restricted roads.

AI Voice Alerts: Hands-free safety notifications for upcoming hazards using the VoiceService.

Real-time Hazard Reporting: A specialized dialog system allowing drivers to report and receive alerts about road conditions.

Multi-Platform Ready: Optimized for Android, iOS, and desktop (Linux/macOS).

🚀 Getting Started
Dependencies: Run flutter pub get to install all packages, including Provider for state management.

Environment: Ensure you have your API keys configured in lib/api_client.dart and lib/constants.dart.

Run: Launch the app via flutter run.

🛠️ Tech Stack
Framework: Flutter

State Management: Provider

Navigation: Custom Route Planning with heavy-vehicle constraints

Utilities: utils.dart for formatting and theme.dart for system-wide light/dark mode support.
