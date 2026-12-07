# RoboKit

**A lightweight, browser-based engineering toolkit for robotics and mechatronics learners.**

RoboKit currently includes:
- **DC motor calculator** — electrical input power, mechanical output power, angular velocity, and estimated efficiency.
- **PID step-response explorer** — a simple numerical simulation with adjustable gains and a plotted response.
- **Differential-drive calculator** — linear velocity, angular velocity, turning radius, and direction of motion.
- **Unit converter** — length, force, pressure, and speed conversions using SI conversion factors.

## Run locally

No build tools, package manager, account, or server are required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Select a tool, edit the values, and calculate.

For a local development server, run `python -m http.server 8000` in this folder and visit `http://localhost:8000`.

## Project structure

```text
robokit/
├── index.html       # Complete client-side application
├── README.md        # Documentation
├── LICENSE          # MIT license
└── CONTRIBUTING.md  # Contribution guide
```

## Technical notes and limitations

- All calculations run locally in the browser. No user inputs are sent to a server.
- The motor calculator uses ideal power relationships; it is not a substitute for manufacturer motor curves or measured efficiency.
- The PID explorer is an educational approximation of a first-order plant with a PID controller. It does not currently model actuator saturation, sensor noise, sample delay, or anti-windup.
- The differential-drive calculator assumes equal wheel radii and no wheel slip.
- Unit conversions use fixed standard conversion factors.

## Roadmap

- Add automated tests for calculation functions.
- Add editable motor datasheet profiles and torque-speed curves.
- Add PID anti-windup and actuator saturation options.
- Add encoder and odometry tools.
- Add exportable calculation reports.
- Improve accessibility and add translations.

## Contributing

Issues, bug reports, documentation improvements, and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a change.

## License

MIT. See [LICENSE](LICENSE).