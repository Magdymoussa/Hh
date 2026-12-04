# Stage 17 – Arabic / English interface

## Included
- Added a language selector to the main window (العربية / English).
- Arabic is the default language when no preference has been saved.
- The selected language is persisted under `%AppData%\\ZYAD GROUP\\AMIR SAT\\language.txt`.
- Main window and weekly scheduler translate their visible static labels, buttons, and DataGrid headers.
- Arabic uses right-to-left layout; English uses left-to-right layout.
- URL and IP address entry fields remain left-to-right for reliable editing while the Arabic UI is active.
- ComboBox display labels are translated without changing the underlying model values used by bindings.

## Validation performed
- Parsed App.xaml, MainWindow.xaml, SchedulerWindow.xaml, and the classic project file as XML.
- Checked that the localization service is registered in the project file.
- Checked that the localization dictionary has no duplicate keys.

## Not yet verified
- A Windows/.NET Framework 4.8 compile and runtime test was not possible in this environment.
- Full visual QA of RTL layout on Windows is still required.
- This stage does not complete all broadcast-engine features. In particular, schedule-boundary seamless switching without restarting FFmpeg remains unfinished; the current scheduler can restart the channel at a boundary.
- A final standalone EXE package has not been built or verified.
