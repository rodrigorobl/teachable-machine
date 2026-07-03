# Teachable Machine Image Model

App de classificação de imagens em tempo real usando webcam, powered by [Google Teachable Machine](https://teachablemachine.withgoogle.com/) e TensorFlow.js.

**Demo ao vivo:** https://teachable-machine-rose.vercel.app

## Como usar

1. Acesse o link da demo
2. Clique em **Iniciar**
3. Permita o acesso à webcam
4. As classes e probabilidades aparecem em tempo real

## Usando seu próprio modelo

1. Treine um modelo em [teachablemachine.withgoogle.com/train/image](https://teachablemachine.withgoogle.com/train/image)
2. Exporte como **TensorFlow.js** → Download
3. Extraia o `.zip` e coloque os arquivos em `my_model/`:

```
my_model/
  model.json
  metadata.json
  weights.bin
```

4. Rode localmente com um servidor HTTP:

```bash
npx serve .
```

## Stack

- HTML + CSS + JavaScript puro (sem frameworks)
- [TensorFlow.js](https://www.tensorflow.org/js)
- [@teachablemachine/image](https://github.com/googlecreativelab/teachablemachine-community/tree/master/libraries/image)
- Deploy: [Vercel](https://vercel.com)
