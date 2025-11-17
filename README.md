# Flutter Wallet 

A beautiful and modern Flutter wallet application UI showcasing credit cards, payment methods, transaction history, and financial analytics.

## Overview

This Flutter project demonstrates a professional wallet application design with a clean, intuitive user interface. It features credit card management, payment tracking, transaction history, and visual analytics using donut charts and progress indicators.

## Features

- **User Profile Section** - Display user information with custom avatars
- **Credit Card Management** - Beautiful credit card display with card details
- **Payment Methods** - Multiple payment options visualization
- **Transaction History** - Track payment and transaction activities
- **Financial Analytics** - Visual representation using donut charts
- **Progress Indicators** - Wave-based progress visualization
- **Responsive Design** - Optimized for various screen sizes
- **Overview Page** - Detailed financial overview with additional analytics

## Project Structure

```
lib/
├── main.dart                 # Application entry point
├── src/
│   ├── app.dart             # App configuration and theme
│   ├── data/
│   │   └── data.dart        # Sample data models
│   ├── models/
│   │   ├── credit_card_model.dart    # Credit card data model
│   │   ├── payment_model.dart        # Payment data model
│   │   └── user_model.dart           # User profile data model
│   ├── pages/
│   │   ├── home_page.dart           # Main home page
│   │   └── overview_page.dart       # Financial overview page
│   ├── utils/
│   │   └── screen_size.dart         # Screen size utilities
│   └── widgets/
│       ├── add_button.dart          # Add payment button widget
│       ├── credit_card.dart         # Credit card display widget
│       ├── donut_charts.dart        # Donut chart visualization
│       ├── payment_card.dart        # Payment card widget
│       ├── percent_indicator.dart   # Percentage indicator widget
│       ├── user_card.dart           # User profile card widget
│       └── wave_progress.dart       # Wave progress indicator widget
├── assets/
│   ├── fonts/                       # Custom fonts
│   └── images/
│       └── users/                   # User avatar images
```

## Screenshots

| Home Page | Overview Page |
|-----------|---------------|
| <img src="screens/homepage.png" width="300" alt="Wallet Home Page"> | <img src="screens/overviewpage.png" width="300" alt="Overview Page"> |
| Displays user profile, credit cards, recent payments, and transaction history | Provides detailed financial analytics and spending statistics with visual charts |

## Key Components

### Home Page
- User profile card with avatar and name
- Credit card carousel display
- Recent payments section
- Transaction history with payment details
- Floating add button for new transactions

### Overview Page
- Financial analytics and spending overview
- Donut charts showing spending categories
- Progress indicators for budget tracking
- Wave progress animations
- Detailed transaction breakdown

### Custom Widgets
- **Credit Card** - Interactive credit card visualization with details
- **User Card** - User profile with avatar and information
- **Payment Card** - Individual payment method display
- **Donut Charts** - Financial data visualization and statistics
- **Wave Progress** - Animated wave-based progress indicators
- **Percent Indicator** - Percentage-based progress display
- **Add Button** - Floating action button for adding transactions

## Getting Started

### Prerequisites

- Flutter SDK (>=2.1.0)
- Dart SDK
- Android Studio / Xcode (for mobile testing)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd flutter_wallet_ui_challenge
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the app**
   ```bash
   flutter run
   ```

## Dependencies

The project uses the following key dependencies:

- **flutter** - Flutter framework
- **cupertino_icons** - iOS style icons
- **charts_flutter** - For rendering charts and analytics visualizations

See `pubspec.yaml` for complete dependency list.

## Build & Deployment

### Build APK (Android)
```bash
flutter build apk --release
```

### Build AAB (Android App Bundle)
```bash
flutter build appbundle --release
```

### Build IPA (iOS)
```bash
flutter build ios --release
```

## Customization

- **Theme** - Modify the theme in `lib/src/app.dart`
- **Data** - Update sample data in `lib/src/data/data.dart`
- **Assets** - Add custom fonts and images in `assets/` directory
- **Colors & Styling** - Adjust widget styling in individual widget files

## Project Architecture

This project follows a clean architecture pattern:

- **Models** - Data structures for credit cards, payments, and users
- **Pages** - Screen layouts and main UI structure
- **Widgets** - Reusable UI components
- **Data** - Mock data and data management
- **Utils** - Helper functions and utilities

## Performance Considerations

- Uses `BouncingScrollPhysics()` for smooth scrolling
- Responsive design with `MediaQuery` for various screen sizes
- Optimized widget rebuilds with `StatelessWidget`
- Custom fonts loaded for consistent typography

## Future Enhancements

- Integration with real backend API
- User authentication and authorization
- Real transaction data
- Payment processing integration
- Dark mode support
- Multi-language support
- Push notifications

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Support

For issues and questions, please open an issue in the repository or contact the development team.

