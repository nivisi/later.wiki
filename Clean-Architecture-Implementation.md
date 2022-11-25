## Flow

The main flow is:

Pages <—> BLoCs <—> Use Cases <—> Repositories <—> Data Sources

## Layers

The app is split in three main folders:
- `presentation`
- `domain`
- `data`

### Presentation

The UI layer of the app. Consists of:
- BLoCs
- Pages and widgets.

Only BLoCs communicate with `domain`.

### Domain

The business logic of the app. Contains `UseCase`s, configs etc

Communicates with repositories from `data`.

### Data

DataBase and API communication. Contains repositories & data sources.


