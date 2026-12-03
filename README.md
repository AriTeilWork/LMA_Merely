# Merely

> **Development is paused** while the move to a new technology stack is being planned.

A personal .NET MAUI application for writing Markdown notes and checking the weather.

![Merely](https://github.com/user-attachments/assets/59166bcc-faaf-4f10-a179-6f53fdb7d312)

## Current features

- Write Markdown with formatting shortcuts and an HTML preview.
- Save, open and rename Markdown files, with a Windows folder picker for Save As.
- Keep a local notes index in SQLite and browse saved notes.
- Request location permission and retrieve a forecast from Open-Meteo.
- Display current weather and daily forecasts, with refresh and error handling.

## Technology

C# · .NET 9 · .NET MAUI · SQLite · Markdig · Open-Meteo

The project targets Android, iOS, Mac Catalyst and Windows. The repository includes a build workflow for Windows and Android; the target list is not a guarantee that every platform has been tested.

## Build status

The current [Windows and Android CI build](https://github.com/AriTeilWork/LMA_Merely/actions) fails during dependency restore. The branch targets .NET 9, while the hosted runner selected .NET 11; the log also reports an unresolved version for `Microsoft.Maui.Controls`. The MAUI toolchain and package configuration need updating before a successful build can be claimed.

## Build and run

Install the .NET 9 SDK and the MAUI tools for your target platform. On Windows, the .NET MAUI workload in Visual Studio supplies the desktop and Android tooling.

Clone the project:

```sh
git clone https://github.com/AriTeilWork/LMA_Merely.git
cd LMA_Merely
```

Build the Windows target from PowerShell:

```powershell
dotnet build MerelyApp/MerelyApp.csproj -f net9.0-windows10.0.19041.0 -p:TargetFrameworks=net9.0-windows10.0.19041.0
```

Open `MerelyApp.sln` in Visual Studio to select a Windows or Android device and run the app. Weather requests need an internet connection; location-based forecasts need location permission.

## Source layout

| Path | Responsibility |
| --- | --- |
| `MerelyApp/MainPage.xaml` and code-behind | Markdown editor, preview and file actions |
| `MerelyApp/NotesBoardPage.xaml` and code-behind | Saved notes interface |
| `MerelyApp/Data/` | Note model and asynchronous SQLite storage |
| `MerelyApp/WeatherPage.xaml` and code-behind | Weather interface and location handling |
| `MerelyApp/Services/` | Weather requests and response parsing |
| `MerelyApp/Utils/` | Formatting and file-name helpers |

## Future ideas

- Task planning and work/rest timers.
- Voice and text assistant interactions.

## License

Merely's source code is available under the [MIT License](LICENSE). Copyright © 2025 Yevhenii Nazarov.

The bundled Open Sans fonts are available under the [Apache License 2.0](MerelyApp/Resources/Raw/OpenSans-LICENSE.txt).

## Contact

For questions or suggestions, contact Yevhenii Nazarov.

* **GitHub:** [https://github.com/AriTeilWork](https://github.com/AriTeilWork)
* **Email:** [AriTeilWork@outlook.com](mailto:AriTeilWork@outlook.com)
