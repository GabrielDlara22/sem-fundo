# Sem Fundo

**Tire o fundo de qualquer foto em segundos, com inteligência artificial rodando dentro do seu navegador.**

A sua foto não é enviada para servidor nenhum. Também não tem cadastro, marca d'água nem limite de uso.

### ▶ [Abrir o Sem Fundo](https://gabrieldlara22.github.io/sem-fundo/)

![Antes e depois: arraste a divisória para comparar](docs/antes-depois.jpg)

## O que dá para fazer

- **Recorte automático:** escolha, arraste ou cole (Ctrl+V) uma foto. A IA separa a pessoa ou o objeto do fundo, inclusive cabelo e bordas finas.
- **Antes e depois:** arraste a divisória sobre a imagem para comparar.
- **Trocar o fundo:** transparente, cores prontas (incluindo o azul claro de foto de documento), qualquer cor, degradês, **o fundo original desfocado** (efeito "modo retrato") ou **outra foto sua**.
- **Pincel:** use *Apagar* para tirar o que sobrou e *Restaurar* para trazer de volta o que a IA tirou sem querer, com desfazer (Ctrl+Z).
- **Baixar:** PNG transparente, JPG, copiar direto para colar em outro lugar, com a opção de cortar rente ao objeto.
- **Figurinha do WhatsApp:** 512×512 em WebP, com contorno branco e abaixo de 100 KB, que é o formato das figurinhas.

![Página inicial](docs/inicio.jpg)

## Como funciona

- O modelo de segmentação **[RMBG-1.4](https://huggingface.co/briaai/RMBG-1.4)**, da BRIA AI, roda no navegador com **[Transformers.js](https://github.com/huggingface/transformers.js)** e ONNX Runtime Web, dentro de um **Web Worker** para a página não travar.
- Se o aparelho tem **WebGPU**, a IA roda na placa de vídeo (fp16), em cerca de 1 segundo por foto. Senão, roda no processador com WebAssembly (versão quantizada em 8 bits, cerca de 44 MB).
- O modelo é baixado só na primeira vez e fica guardado no cache do navegador.
- A máscara volta com 256 níveis de transparência. Ela é ampliada para o tamanho da foto e combinada com o original por composição de canvas.
- **Fundo desfocado sem auréola:** o objeto é retirado antes de desfocar, e o buraco é preenchido pelo próprio fundo espalhado (convolução normalizada). Assim o cabelo não deixa uma mancha escura em volta.
- **Contorno da figurinha:** a silhueta do objeto é carimbada em branco em vários ângulos ao redor, o que funciona como uma dilatação morfológica.

Tudo fica num único `index.html`, sem build e sem servidor.

## Licença

O código deste repositório está sob a licença MIT.

O modelo **RMBG-1.4** é da [BRIA AI](https://bria.ai) e tem licença própria, **para uso não comercial** ([detalhes](https://huggingface.co/briaai/RMBG-1.4)). Para uso comercial do modelo, consulte a BRIA.
