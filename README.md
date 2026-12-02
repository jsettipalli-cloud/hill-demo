# hil-demo: hardware-in-the-loop test harness (simulated device)  jagan 

A small Pytest framework that tests a device over a serial-style link. The device here is a
software simulator, but the harness talks to it through pyserial, so the same tests can run
against a real board by changing one argument.

## Layout
- `simulator/firmware_sim.py`: simulated firmware (line-based command protocol, fault injection)
- `hil/device.py`: device driver (send command, read reply, timeout handling)
- `tests/`: functional, protocol/negative and reliability tests (parametrized; one soak test)
- `Dockerfile`, `.github/workflows/ci.yml`: containerised run and CI with a JUnit report artifact

## Run
    pip install -r requirements.txt
    pytest                          # against the simulator
    pytest -m "not soak"            # skip the long test
    pytest --port /dev/ttyUSB0      # against real hardware speaking the same protocol
    docker build -t hil-demo . && docker run --rm hil-demo

## Protocol
PING, VERSION, TEMP, LED ON|OFF, LED?, BOOTS, RESET, FAULT SILENT <n> (simulator only).
Replies are one line; errors start with `ERR`.

## Ideas to extend
- Run the simulator behind an MQTT broker (Mosquitto in Docker) and test publish/subscribe flows
- Add pytest-html reports and a Playwright test for a dashboard that shows the device state
- Flash a Raspberry Pi Pico or ESP32 with a matching sketch and run the suite with `--port`
