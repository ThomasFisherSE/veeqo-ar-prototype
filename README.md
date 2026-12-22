# Veeqo AR Prototype

A prototype Android app for warehouse workers. Point the device at a QR code on a box, and the
product's details appear in augmented reality.

Built in 2018 as a student team project at Swansea University, in collaboration with
[Veeqo](https://www.veeqo.com/). It is no longer maintained.

## What it does

- Scans QR codes while tracking AR markers through the same camera.
- Looks the product up through the Veeqo API.
- Shows its title, total and physical stock, price, and whether a stock check is needed.
- Vibrates when a product is found, and reports invalid QR codes.
- Opens the product's page in Veeqo when its details are tapped.

## Built with

- Unity 2017.1.2f1 and C#
- [ARToolKit 5](https://github.com/artoolkit) for marker tracking
- ZXing for QR decoding, with [UnityBarcodeScanner](https://github.com/kefniark/UnityBarcodeScanner)
- Json.NET for Unity

The app's own code is in `VeeqoAR/Assets/_Scripts`.

## Setup

1. Open the `VeeqoAR` folder in Unity 2017.1.2f1.
2. Save a Veeqo API key as `VeeqoAR/Assets/Resources/veeqo-api-key.txt`. Git ignores this folder.
3. Open `Assets/_Scenes/CameraScene.unity` and build for Android.

QR codes must contain a Veeqo API product URL, such as `https://api.veeqo.com/products/<id>`.

The key is bundled into the built app, where it can be extracted, so don't distribute builds.

## Team

Made by Thomas Fisher (ThomasFisherSE), K-Aspinall, meffersino and therealbaylife.

## About this repository

The history was rewritten to remove API keys, Unity's generated `Library` folder and the bundled
ARToolKit desktop tools. Original authors, dates and commit messages are unchanged.

## Licences

Third-party components keep their own licences. ARToolKit's is in
`VeeqoAR/Assets/ARToolKit5-Unity/LICENSE.txt`. No licence is granted for the rest of the code.
