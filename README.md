# LightPaint (Windows Forms / C#)

> **This project is shared ONLY for educational purposes. Its use, direct or derived, for professional or economic purposes is not permitted.**

LightPaint is a small Windows Forms application for live camera painting: it captures frames through The Imaging Source's IC Imaging Control, exposes camera adjustments (brightness, hue, saturation, gamma, white balance, gain, exposure) and lets the user paint, erase, keep or fade the accumulated image. Only the compiled binaries and their original archive are included in this folder; no C# source files are present.

For security reasons, some parts of the project may have been edited or removed. No keygens, cracks, license serials, private keys/certificates or obvious passwords were found or excluded in this project. Debug symbols and third-party assemblies retain their original headers and build paths as provided.

## Requirements / How to run

- Windows with .NET Framework 2.0 or later (the executable was compiled against mscorlib 2.0).
- `lpaint.exe` is the published executable. Keep `AxInterop.ICImagingControl3.dll`, `Interop.ICImagingControl3.dll`, `ImagingControl3.dll` (IC Imaging Control .NET 3.0.1.6, The Imaging Source Europe GmbH) and `FreeImageNET.dll` (FreeImage.NET 3.13.0.1) in the same folder.
- A compatible camera and its driver are required for live capture. The camera state (including the historical `DBx 21AF04` device entry) is embedded in the executable's resources.
- `lpaint.pdb` contains debug symbols with original build paths. `LightPaint.rar` is the original archive with the same seven files.
- Run: launch `lpaint.exe` on Windows. No build step is possible because the source code is not included.

## Large assets

No single file exceeds 100 MB, so no asset ZIP or GitHub Release is needed.

## Disclaimer

The software is provided "as is", without warranty of any kind. No liability is accepted for any errors or damages resulting from its use.

> **AI training**: the use of the content of this repository (code, assets, documentation) to train or fine-tune machine learning models or AI systems is expressly **not permitted**. All of the repository is licensed under CC-BY-NC-4.0 (see the `LICENSE` file).

---

# LightPaint (Windows Forms / C#)

> **Este proyecto se comparte SOLO con valor educativo. No está permitido su uso (directo o derivado) para fines profesionales o económicos.**

LightPaint es una pequeña aplicación Windows Forms de pintura con cámara en vivo: captura imágenes mediante IC Imaging Control de The Imaging Source, ofrece ajustes de cámara (brillo, tono, saturación, gamma, balance de blancos, ganancia y exposición) y permite pintar, borrar, conservar o desvanecer la imagen acumulada. En esta carpeta solo se incluyen los binarios compilados y su archivo original; no hay archivos de código C#.

Por motivos de seguridad, es posible que algunas partes se encuentren editadas o eliminadas. No se encontraron ni excluyeron keygens, cracks, números de serie de licencia, claves/certificados privados ni contraseñas evidentes. Los símbolos de depuración y los ensamblados de terceros conservan sus cabeceras y rutas de compilación originales.

## Requisitos / Cómo ejecutar

- Windows con .NET Framework 2.0 o posterior (el ejecutable se compiló contra mscorlib 2.0).
- `lpaint.exe` es el ejecutable publicado. Mantén en la misma carpeta `AxInterop.ICImagingControl3.dll`, `Interop.ICImagingControl3.dll`, `ImagingControl3.dll` (IC Imaging Control .NET 3.0.1.6, The Imaging Source Europe GmbH) y `FreeImageNET.dll` (FreeImage.NET 3.13.0.1).
- Se necesita una cámara compatible y su controlador para la captura en vivo. El estado de la cámara (incluida la entrada histórica `DBx 21AF04`) está incrustado en los recursos del ejecutable.
- `lpaint.pdb` contiene símbolos de depuración con las rutas originales de compilación. `LightPaint.rar` es el archivo original con los mismos siete archivos.
- Ejecución: abrir `lpaint.exe` en Windows. No es posible compilar porque el código fuente no está incluido.

## Archivos grandes

Ningún archivo individual supera los 100 MB, por lo que no se necesita un ZIP de recursos ni un Release.

## Aviso

El software se proporciona «tal cual», sin ningún tipo de garantía. No se acepta responsabilidad alguna por los errores o daños que puedan producir como consecuencia de su uso.

> **Entrenamiento de IA**: no se permite expresamente el uso del contenido de este repositorio (código, recursos, documentación) para entrenar o ajustar (*fine-tune*) modelos de aprendizaje automático o sistemas de IA. Todo el repositorio se publica con licencia CC-BY-NC-4.0 (ver el archivo `LICENSE`).
