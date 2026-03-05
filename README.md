# Visual Network Monitor

A powerful, easy-to-use Windows desktop application for network monitoring and visualization. Keep an eye on your network hosts with real-time ICMP ping checks, interactive map display, and email notifications.

![Main Interface](VNMPics/FullScreen.jpg)

---

## Features

- **Ping-based monitoring** – Track availability and response times of network hosts via ICMP with customizable intervals.
- **Interactive map view** – Upload a custom floor plan or map and place host icons with drag-and-drop positioning, scaling, and parent-child relationships.
- **Per-host statistics** – Live response time graphs and action logs for each monitored host.
- **Email/SMTP notifications** – Get notified on host status changes via email (configurable SMTP settings).
- **Range scanning** – Quickly scan IP ranges and add multiple hosts at once.
- **Category organization** – Group hosts into custom categories with icons and colors.
- **Low resource usage** – Optimized for monitoring hundreds of hosts with minimal CPU and network load.
- **Portable build** – Available as a portable executable; no installation required.
- **Logging** – Built-in log viewer with search, sorting, and file export.

---

## Requirements

- **OS:** Windows 10/11 (x64)
- **.NET Runtime:** [.NET Core 3.1 Runtime](https://dotnet.microsoft.com/download/dotnet/3.1) (already included in portable build)
- **Network:** ICMP echo (ping) must be allowed by firewall

---

## Getting Started

1. Download the latest portable build from the [Releases](https://github.com/samir-mmd/VisualNetworkMonitorOld/releases) page (or use `bin/Debug/VNMPortable.rar`).
2. Extract the archive to any folder.
3. Run `VNM2020.exe`.
4. Add categories and hosts using the "+" buttons.
5. (Optional) Upload a custom map via Settings → Choose Map.
6. (Optional) Configure email notifications in Settings → Mail.

---

## Usage Highlights

- **Add a category:** Click "+" in the host list, choose an icon and name.
- **Add hosts:** Inside a category, click "+", enter IP/hostname, name, and update interval. Use "Add Range" to scan subnets.
- **Place hosts on map:** Drag icons from the top-left corner onto your map. Hold `Ctrl` + mouse wheel to scale. `Ctrl` + click another host to set parent.
- **View details:** Expand a host in the list to see its live graph and recent actions.
- **Logs:** Click "Log Window" to browse and search historical events.

---

## Project Structure

- `VNM2020/` – WPF application project (.NET Core 3.1)
- `Models/` – Data models (Host, Category, ActionLog, etc.)
- `ViewModels/` – MVVM view models
- `Views/` – XAML UI views
- `Services/` – Ping service, mail service, logging
- `Navigation/` – Page navigation logic
- `Resources/` – Icons and images
- `VNMPics/` – Screenshots and GIF demos

---

## Build from Source

```bash
git clone https://github.com/samir-mmd/VisualNetworkMonitorOld.git
cd VisualNetworkMonitorOld
dotnet restore
dotnet build -c Release
```

The executable will be at `bin/Release/netcoreapp3.1/VNM2020.exe`.

---

## Configuration

- **Maps:** Place `.png`/`.jpg` map files in the `/Maps` folder (create it if missing). They appear in Settings → Choose Map.
- **Icons:** Drop custom icons into the `/Icons` folder and restart to see them in the category editor.
- **Logs:** Stored in the executable directory under `Logs/` (configurable).

---

## License

[MIT](LICENSE) – Feel free to modify and distribute.

---

## Support

For issues, feature requests, or contributions, please open an issue or pull request on GitHub.

---

*Visual Network Monitor – Keep your infrastructure in sight.*