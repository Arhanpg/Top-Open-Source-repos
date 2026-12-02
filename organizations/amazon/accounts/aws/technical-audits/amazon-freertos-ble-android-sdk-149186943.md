# aws/amazon-freertos-ble-android-sdk

- Company: Amazon
- GitHub account: [aws](https://github.com/aws)
- Repository: https://github.com/aws/amazon-freertos-ble-android-sdk
- Default branch inspected: master
- Repository ID: 149186943
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary build/package metadata and selected implementation files inspected; no build, tests, hardware/device session, API call, cluster deployment or runtime validation executed.
- Confidence: high for documented project purpose/features; medium for compatibility and dependency interpretation.

## Project purpose

FreeRTOS BLE Mobile SDK for Android is a Java Android library for discovering and connecting to nearby FreeRTOS devices over Bluetooth Low Energy, provisioning Wi-Fi credentials to supported devices and proxying MQTT messages between a device and AWS IoT.

## Why this project is used

It was designed for Android companion apps that provision and interact with FreeRTOS-powered IoT devices without implementing the BLE discovery, GATT command framing, CBOR control messages and AWS IoT MQTT proxy logic themselves.

## Core features

- **BLE device discovery:** AmazonFreeRTOSManager scans for devices matching the default FreeRTOS service UUID, permits custom scan filters, reports scan results by callback and stops scans after a configurable duration.
- **BLE connection and GATT operations:** AmazonFreeRTOSDevice maintains a BluetoothGatt connection and manages service discovery, characteristic reads/writes, descriptor notifications, MTU requests and connection state.
- **Wi-Fi network provisioning:** Provides ListNetwork, SaveNetwork, EditNetwork and DeleteNetwork request/response types to manage Wi-Fi networks on supported devices; save requests encode SSID, BSSID, PSK, security, index and connect-now values in CBOR.
- **MQTT proxy control and messages:** The MQTT proxy service enables/disables device-side proxy state and represents MQTT CONNECT, PUBLISH, SUBSCRIBE, UNSUBSCRIBE, PING and acknowledgement packet types.
- **AWS IoT connectivity:** The device object uses AWS IoT Android SDK MQTT manager/callbacks and an AWS credentials provider to manage broker connectivity and message flow.
- **Sample Android application:** The demo includes device scan, Wi-Fi credential entry and MQTT proxy screens to illustrate the library's provisioning and proxy workflows.
- **Maven AAR publication:** The library Gradle module configures Android AAR publication and signing to a Maven repository.

## Technology stack

- Languages: Java, XML, Gradle
- Frameworks/libraries: Android SDK BLE/GATT APIs; AWS IoT Android SDK MQTT client; CBOR encoding; Android Support AppCompat
- Dependencies: com.amazonaws:aws-android-sdk-iot 2.13.5, co.nstant.in:cbor 0.8, com.android.support:appcompat-v7 26.1.0, Lombok 1.18.4, JUnit 4.12
- Build/package tools: Gradle; Android Gradle Plugin; Maven Publish; Gradle Signing
- Runtimes: Android API 23+ (minSdk); Android 8-era SDK configuration: compile/target SDK 26
- Databases/storage: Not established / not applicable
- Infrastructure: FreeRTOS BLE devices; AWS IoT MQTT broker/cloud; AWS credentials provider
- Platforms: Android 6.0/API 23 or later; Bluetooth 4.2 or later; Wi-Fi provisioning explicitly documented for Espressif ESP32-DevKitC

## Setup and usage

- The repository README prominently marks the project DEPRECATED as of 31 July 2023 and says it will receive no further updates or new contributions; it recommends AWS Amplify documentation for new Android/AWS integrations and Android's current BLE guide for BLE APIs.
- The historical setup required Android API 23+, Bluetooth 4.2+, Bluetooth and location permissions, and Android Location Services to perform BLE scanning.
- Add `software.amazon.freertos:amazonfreertossdk` from Maven Central or include the local `amazonfreertossdk` Gradle module.
- Construct AmazonFreeRTOSManager with an Android Context and BluetoothAdapter, scan for devices, connect to a device, then use its network configuration or MQTT proxy APIs.
- Wi-Fi provisioning is documented only for Espressif ESP32-DevKitC devices. Configure AWS IoT credentials/broker settings before using the MQTT proxy.
- README, Android library Gradle file, AmazonFreeRTOSManager.java, AmazonFreeRTOSDevice.java, SaveNetworkReq.java and MqttProxyControl.java were inspected; no build, BLE pairing, Wi-Fi provisioning or AWS IoT MQTT session was run.

## Limitations and caveats

- Deprecated on 31 July 2023; the maintainers explicitly state there will be no more updates or accepted contributions. Treat it as a legacy sample, not a recommended new integration.
- The build uses old Android Support Library/AppCompat 26.1.0, compile/target SDK 26 and AWS IoT Android SDK 2.13.5; compatibility with modern Android requirements and security changes is unverified.
- The README limits Wi-Fi provisioning support to Espressif ESP32-DevKitC devices.
- BLE scanning relies on legacy location permission/location-service requirements in the documented setup; Android's newer BLE permission model is not addressed by this archived README.
- No device interoperability, pairing, Wi-Fi configuration, MQTT proxy, security or build validation was performed.

## Evidence and provenance

- Upstream README: https://github.com/aws/amazon-freertos-ble-android-sdk/blob/master/README.md
- README blob SHA recorded in catalogue evidence: `f6711795a9091603a2973898c03c470b82819cce`
- Manifests/build metadata inspected: build.gradle, amazonfreertossdk/build.gradle, app/build.gradle
- Selected implementation files inspected: amazonfreertossdk/src/main/java/software/amazon/freertos/amazonfreertossdk/AmazonFreeRTOSManager.java, amazonfreertossdk/src/main/java/software/amazon/freertos/amazonfreertossdk/AmazonFreeRTOSDevice.java, amazonfreertossdk/src/main/java/software/amazon/freertos/amazonfreertossdk/networkconfig/SaveNetworkReq.java, amazonfreertossdk/src/main/java/software/amazon/freertos/amazonfreertossdk/mqttproxy/MqttProxyControl.java, amazonfreertossdk/build.gradle
- Company/account mapping: verified in `config/company_accounts.csv`.
- This is a manual README/manifest/selected-source review, not an exhaustive source-code, build, test, integration, security, deployment or performance audit.
