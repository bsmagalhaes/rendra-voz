# Rendra Voz

Arquivos de voz que a Rendra IDE baixa quando você liga o Ditar ou o Ouvir: modelos de voz e de reconhecimento de fala, programas de apoio e os estilos de voz da Rendra. Tudo roda no seu computador. Nenhum áudio sai dele.

Este repositório não tem código de produto. Ele só hospeda, nas releases, os arquivos que a IDE baixa, junto com os avisos de licença e a fonte dos componentes de terceiros.

## Como a IDE usa estes arquivos

- A IDE conhece o nome, o tamanho e o **sha256** de cada arquivo. O hash está no código da IDE, nunca vem do servidor. Arquivo que não bate é apagado e não é executado.
- O download acontece só quando você pede (um clique em Falar ou Ouvir), mostra o tamanho antes e guarda os arquivos para sempre. Em Configurações, "Remover voz" apaga tudo.
- Se este repositório estiver fora do ar, a IDE baixa os modelos e o pacote do whisper.cpp das fontes oficiais (GitHub do whisper.cpp e do kokoro-onnx, Hugging Face), conferindo o mesmo sha256. Os demais arquivos (programas do Ouvir, as três vozes `rendra-*.npy` e o runtime do Visual C++) só existem aqui.
- Nada é instalado em segundo plano. Os programas só existem como processo enquanto a voz está em uso.

## Arquivos da release `voz-v1`

| Arquivo | Para quê | Origem | Licença |
|---|---|---|---|
| `ggml-base-q5_1.bin`, `ggml-small-q5_1.bin` | reconhecimento de fala (Ditar) | Whisper base e small quantizados, de `ggerganov/whisper.cpp` | MIT |
| `ggml-silero-v5.1.2.bin` | detector de fala | Silero VAD v5.1.2, de `ggml-org/whisper-vad` | MIT |
| `win32-x64-whisper-cli.exe` e DLLs (`win32-x64-whisper.dll`, `win32-x64-ggml*.dll`) | executa o reconhecimento de fala no Windows x64 | whisper.cpp, release `b5907` oficial, sem alteração | MIT |
| `kokoro-v1.0.onnx`, `voices-v1.0.bin` | voz sintética (Ouvir) | Kokoro v1.0, de `thewh1teagle/kokoro-onnx` | Apache 2.0 |
| `rendra-neutra.npy`, `rendra-feminina.npy`, `rendra-masculina.npy` | as três vozes da Rendra | combinações das vozes Kokoro `pf_dora` e `pm_alex` | Apache 2.0, ver avisos |
| `win32-x64-onnxruntime.dll`, `win32-x64-onnxruntime_binding.node`, `win32-x64-ort-rendra.js` | executa o modelo de voz no Windows x64 (só CPU) | onnxruntime-node 1.31.1, da Microsoft; o JavaScript do onnxruntime-node e do onnxruntime-common vira o `ort-rendra.js` | MIT |
| `win32-x64-espeak-ng.exe`, `win32-x64-libespeak-ng.dll` e `win32-x64-espeak-ng-data-*` | converte o texto em fonemas para a voz (Windows x64) | espeak-ng 1.52.0, do `espeak-ng.msi` oficial, com os dados de português e inglês | GPL-3.0 |
| `espeak-ng-1.52.0-fonte.tar.gz`, `pcaudiolib-e907571-fonte.tar.gz` | fonte correspondente ao espeak-ng distribuído | espeak-ng, tag `1.52.0`, e pcaudiolib, commit `e907571` | GPL-3.0 |
| `win32-x64-vcruntime140.dll`, `win32-x64-vcruntime140_1.dll`, `win32-x64-msvcp140.dll`, `win32-x64-msvcp140_1.dll`, `win32-x64-msvcp140_atomic_wait.dll` | runtime do Visual C++ que os programas acima usam | Microsoft Visual C++ Redistributable 14.51.36247.0, sem alteração | termos da Microsoft |
| `ThirdPartyNotices.txt` | avisos de terceiros do onnxruntime | onnxruntime v1.31.1 | MIT |

`SHA256SUMS.txt` na release lista o hash de cada arquivo. Os hashes dos modelos, para conferência:

```
422f1ae452ade6f30a004d7e5c6a43195e4433bc370bf23fac9cc591f01a8898  ggml-base-q5_1.bin
ae85e4a935d7a567bd102fe55afc16bb595bdb618e11b2fc7591bc08120411bb  ggml-small-q5_1.bin
29940d98d42b91fbd05ce489f3ecf7c72f0a42f027e4875919a28fb4c04ea2cf  ggml-silero-v5.1.2.bin
7d5df8ecf7d4b1878015a32686053fd0eebe2bc377234608764cc0ef3636a6c5  kokoro-v1.0.onnx
bca610b8308e8d99f32e6fe4197e7ec01679264efed0cac9140fe9c29f1fbf7d  voices-v1.0.bin
```

## Licenças e avisos

Cada componente segue a licença do seu autor; a Licença Rendra, que vale para a Rendra IDE, não se aplica a eles e não restringe o que a licença deles garante.

- **whisper.cpp** (Georgi Gerganov e colaboradores), licença MIT. Os binários da release `b5907` foram redistribuídos sem alteração.
- **Whisper** (OpenAI), pesos sob licença MIT, na conversão do whisper.cpp.
- **Silero VAD** (Silero Team), licença MIT.
- **Kokoro v1.0** (hexgrad), pesos e vozes sob licença Apache 2.0, e **kokoro-onnx** (thewh1teagle), licença MIT.
- **Vozes da Rendra** (`rendra-neutra.npy`, `rendra-feminina.npy`, `rendra-masculina.npy`): vetores de estilo calculados a partir das vozes `pf_dora` e `pm_alex` do Kokoro. São obra derivada de material sob Apache 2.0: mantêm a licença Apache 2.0 e este aviso de modificação (a seção 4 da licença exige indicar que o material foi alterado).
- **onnxruntime** (Microsoft), licença MIT, com o `ThirdPartyNotices` da Microsoft junto (`ThirdPartyNotices.txt`, na release). A release distribui `onnxruntime.dll`, `onnxruntime_binding.node` e o `ort-rendra.js`.
- **Microsoft Visual C++ Runtime** (versão 14.51.36247.0), Copyright (c) Microsoft Corporation. As cinco DLLs foram redistribuídas sem alteração, junto do programa, como arquivos do Visual C++ Redistributable, conforme os termos de licença desse redistribuível. Não estão sob a licença MIT.
- **espeak-ng**, licença **GPL-3.0**. A Rendra IDE não liga o espeak-ng ao seu código: chama o programa como processo separado, trocando só texto. A **fonte exata do binário distribuído**, com os scripts de construção, fica na mesma release (`espeak-ng-1.52.0-fonte.tar.gz`; a biblioteca embute o pcaudiolib, também GPL-3.0, cuja fonte está em `pcaudiolib-e907571-fonte.tar.gz`) e a oferta de fonte vale por pelo menos 3 anos a partir da publicação. O texto da GPL-3.0 está em `licencas/` neste repositório e na pasta `licenses/` da Rendra IDE.

Os textos completos das licenças ficam em `licencas/` neste repositório.

## Verificar um arquivo à mão

```
sha256sum ggml-base-q5_1.bin     # Linux e macOS
certutil -hashfile ggml-base-q5_1.bin SHA256     # Windows
```

## Contato

Bruno Magalhaes, contato@brunomagalhaes.me.
