# RTOS Flight Controller Final

STM32F411 tabanli RTOS flight-controller projesi. Repo; FreeRTOS firmware
katmanlarini, MPU6050/BMP180/servo suruculerini, sensor toplama, navigasyon,
ucus kontrol, actuator yonetimi, telemetri cikisi, host testleri ve canli
telemetri dashboard araclarini icerir.

## Repository Layout

- `App/`: Uygulama katmanlari: Sensor Acquisition, Navigation, Flight Control,
  Actuator ve Telemetry.
- `Core/`: STM32CubeMX tarafindan uretilen core kaynaklar ve FreeRTOS girisleri.
- `Drivers/`: STM32 HAL/CMSIS, BMP180, MPU6050 submodule ve servo suruculeri.
- `Platform/STM32/`: Uygulama ile STM32 HAL arasindaki adapter katmani.
- `Middlewares/`: FreeRTOS kaynaklari.
- `tests/host/`: Host tarafinda calisan GoogleTest tabanli birim testleri.
- `Tools/TelemetryDashboard/`: Vite tabanli web telemetri dashboard'u ve
  serial/WebSocket bridge araclari.
- `matlab/`: Seri porttan canli telemetri okuma, frame parse etme ve plot etme
  araclari.
- `Docs/`: Proje notlari, telemetri planlari ve sensor referans dokumanlari.

## Requirements

- Git ve submodule destegi
- CMake 3.22+
- Ninja
- ARM embedded toolchain: `arm-none-eabi-gcc`
- STM32CubeMX veya STM32CubeIDE (opsiyonel, `.ioc` guncellemeleri icin)
- Node.js ve npm (telemetri dashboard icin)
- MATLAB (MATLAB canli telemetri araclari icin)

## Clone

```bash
git clone --recursive <repo-url>
cd rtos_flight_controller_final
```

Repo zaten klonlandiysa MPU6050 submodule'unu almak icin:

```bash
git submodule update --init --recursive
```

## Firmware Build

Debug firmware build:

```bash
cmake --preset Debug
cmake --build --preset Debug
```

Release firmware build:

```bash
cmake --preset Release
cmake --build --preset Release
```

Build ciktilari `build/Debug` veya `build/Release` altinda olusur.

## Host Tests

Host testleri embedded toolchain yerine yerel C/C++ compiler ile calistirilir:

```bash
cmake -S tests/host -B build/host-tests
cmake --build build/host-tests
ctest --test-dir build/host-tests --output-on-failure
```

## Telemetry Dashboard

Web tabanli dashboard firmware tarafindan uretilen telemetri paketlerini
gorsellestirir. Dashboard eksik alanlari tahmin etmez; sadece pakette gelen
verileri gosterir.

```bash
cd Tools/TelemetryDashboard
npm install
npm run dev
```

Ardindan Vite'in yazdigi localhost adresini Chrome ile acin. Seri port ile
dogrudan baglanmak icin dashboard'daki `Serial` aksiyonunu, WebSocket relay
icin `WiFi` aksiyonunu kullanin.

Serial-to-WebSocket bridge ornegi:

```bash
npm run serial:list
npm run serial:bridge -- --port=/dev/tty.usbmodemXXXX --baud=115200
```

## MATLAB Live Telemetry

MATLAB'da repo kokunden:

```matlab
run_live_telemetry
```

Portu elle secmek icin:

```matlab
run_live_telemetry("Port", "/dev/cu.usbserial-1410")
```

Detaylar ve MATLAB test scriptleri icin `matlab/README.md` dosyasina bakin.

## Notes

- Firmware hedefi STM32F411XE olarak ayarlanmistir.
- Telemetri protokolu ve dashboard ayrintilari
  `Tools/TelemetryDashboard/README.md` ve `Docs/Telemetry/` altindadir.
- CubeMX guncellemelerinde elle eklenen `App/`, `Drivers/` ve `Platform/`
  kaynaklarinin CMake baglantilarini kontrol edin.
