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
