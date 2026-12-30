# Guía de Contribución

¡Gracias por tu interés en contribuir a **Retro Notepad (C++20 / Win32)**!

## Cómo contribuir

1. Revisa los *issues* abiertos o abre uno nuevo antes de iniciar cambios grandes.
2. Haz un *fork* del repositorio y crea una rama descriptiva (`feat/...`, `fix/...`, `docs/...`).
3. Mantén compatibilidad con `/W4 /WX` y las banderas de hardening en `CMakeLists.txt`.
4. Compila y ejecuta la suite de QA antes de abrir un Pull Request:

```powershell
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
.\run_qa_suite.ps1 -ExePath "$PWD\build\RetroNotepad.exe"
```

5. Nunca subas ejecutables (`.exe`) ni artefactos de `build/` al repositorio; los binarios se publican mediante **GitHub Releases**.
6. Sigue el [Código de Conducta](CODE_OF_CONDUCT.md).
