# Merely

A personal .NET MAUI application for writing Markdown notes and checking the weather.

![Merely](https://github.com/user-attachments/assets/59166bcc-faaf-4f10-a179-6f53fdb7d312)

**Status:** in development. The current code includes a Markdown editor, a local notes board and a weather screen. The broader life-management features are planned separately.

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

## Roadmap

- Task planning and work/rest timers.
- Voice and text assistant interactions.

These are planned features and are not presented as complete in the current version.

## About the Project

Merely is developed by **Yevhenii Nazarov**. All rights to the software belong to the author.

## License

The software is distributed under the **Merely License 1.0.0**. The full license text is available in the LICENSE file.

**Author:** Yevhenii Nazarov ([GitHub](https://github.com/AriTeilWork))
**Commercial Use:** Commercial use of the software is only allowed with written permission from the author. For commercial inquiries, contact: [AriTeilWork@outlook.com](mailto:AriTeilWork@outlook.com).
**Derivative Projects:** Derivative projects created by the author may be closed-source (proprietary) and are not required to be open access.

## Contact

For questions, suggestions, or commercial inquiries:

* **GitHub:** [https://github.com/AriTeilWork](https://github.com/AriTeilWork)
* **Email:** [AriTeilWork@outlook.com](mailto:AriTeilWork@outlook.com)
