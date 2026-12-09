# Tummoc — SwiftUI Shopping Experience

A SwiftUI sample application for browsing items and managing a simple shopping workflow. The project demonstrates state-driven screens, reusable views, and view-model based state management.

## Features

- Browse the available item catalogue.
- Explore items by category.
- Open item details.
- Add and remove items from favourites.
- Add items to a cart and review the selection.

## Built With

- Swift
- SwiftUI
- `ObservableObject` and `@Published` for observable screen state
- A view / view-model / model folder structure

## Project Structure

```text
tummoc/
├── Model/       # Item model
├── View/        # Main, detail, cart, favourites and category views
└── ViewModel/   # Main screen state and actions
```

## Run Locally

1. Clone this repository.
2. Open `tummoc.xcodeproj` in Xcode.
3. Select the app scheme and an available iOS simulator.
4. Build and run.

The project does not currently include a payment gateway. The repository is presented as a sample shopping experience, not a production commerce system.

## Areas Demonstrated

- Composing screens with SwiftUI.
- Sharing observable state between views.
- Modelling item selection, favourites and cart interactions.
- Organising UI code into separate view and model files.

## Screenshots

Screenshots are not included yet. Add captures from a real simulator run here when available.

## Repository

[Browse the source code](https://github.com/bharadwaj23456/Tummoc)
