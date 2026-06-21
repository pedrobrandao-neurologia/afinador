# 🎵 Diapasão — Afinador & Metrônomo

Afinador cromático e metrônomo profissionais para violão e guitarra, em um único
arquivo HTML. Funciona **100% offline** na tela de início do iPhone (PWA), sem
login, sem nuvem, sem rastreamento e sem anúncios. Todos os seus presets ficam
salvos **localmente** no aparelho.

👉 **Como instalar no iPhone:** abra o app no Safari, toque em **Compartilhar** →
**Adicionar à Tela de Início**. Ele abre em tela cheia e funciona offline.

---

## ✨ Funcionalidades

### Afinador
- **Afinador cromático** por microfone, com detecção de pitch por autocorrelação
  (agulha, cents e frequência em Hz em tempo real).
- **Diapasão ajustável (A4 de 415 a 466 Hz)** — para tocar com piano antigo,
  gravações ou afinações históricas.
- **Sensibilidade do microfone** ajustável, com média móvel para estabilizar a
  leitura em ambientes ruidosos.
- **Bipe de confirmação** + destaque verde quando a corda chega no tom (±5 cents).
- **Tom de referência e drone contínuo** (oscilador) para afinar e treinar o
  ouvido relativo.
- **Travar corda**: toque numa corda para fixar o alvo; toque de novo para voltar
  ao modo automático.
- **Afinações prontas**: Padrão, Drop D, Drop C, meio-tom abaixo, um tom abaixo,
  DADGAD, Open D/G/E/A/C e mais.
- **Afinações personalizadas** — monte a sua e **salve com nome** (persistido no
  aparelho, sem limite).

### Metrônomo
- **Faixa ampla de 20 a 400 BPM**, com slider, passo fino e nome do andamento
  (Largo → Prestissimo).
- **Bater tempo** (tap tempo).
- **Subdivisões**: tempo, colcheias, tercinas, semicolcheias e **swing**.
- **Acento por batida**: toque em cada batida para alternar **acento → normal →
  muda**.
- **4 timbres**: Click, Bloco, Bipe e Cowbell, com acento sonoro.
- **Contagem de entrada** (1 compasso) antes de iniciar.
- **Acelerador de andamento** (coach): +N BPM a cada M compassos, até um limite.
- **Treino de silêncio**: muta uma porcentagem das batidas para desenvolver o
  tempo interno.
- **Pista visual forte**: pontos que piscam, pêndulo e **flash de tela** na batida
  forte.
- **Setlist / presets de música** — salve BPM + compasso + subdivisão + acentos +
  som com um nome e recarregue com um toque (local e ilimitado).

### Transversais
- **Offline de verdade** via Service Worker + Web App Manifest.
- **Tema claro/escuro** com um toque.
- **Acessível**: navegação por teclado, foco visível e respeito a
  `prefers-reduced-motion`.
- **Privacidade total**: nada sai do aparelho.

---

## 🚀 Como usar / publicar

É um app estático. Basta servir os arquivos por **HTTPS** (o microfone e o
Service Worker exigem HTTPS, exceto em `localhost`).

**GitHub Pages (recomendado):**
1. Em *Settings → Pages*, publique a branch `main` (pasta raiz).
2. Acesse `https://<usuario>.github.io/afinador/`.

Localmente:

```bash
python3 -m http.server 8000
# abra http://localhost:8000
```

---

## 📁 Estrutura

| Arquivo | Função |
|---|---|
| `index.html` | App completo (UI + lógica do afinador e do metrônomo) |
| `sw.js` | Service Worker — cache offline (app shell + fontes) |
| `manifest.webmanifest` | Metadados do PWA (nome, ícones, cores) |
| `icon-180/192/512.png` | Ícones do app |

---

## ℹ️ Notas técnicas (PWA no iPhone)

Alguns recursos "de palco" comuns em apps nativos têm limitações no Safari/iOS e
ficam **fora de escopo** nesta versão web:

- **Vibração/haptics**: `navigator.vibrate` não é suportado no Safari do iOS.
- **Áudio com a tela bloqueada / em segundo plano**: o iOS suspende o Web Audio
  fora de foco.
- **MIDI / Ableton Link / pedal**: o Web MIDI é limitado/ausente no Safari iOS.

O **flash de tela** (alternativa ao flash da câmera) funciona normalmente.

---

## 🔒 Privacidade

O app **não coleta nada**. O microfone é processado apenas no aparelho e o áudio
nunca é gravado nem enviado. Presets, afinações e preferências ficam no
`localStorage` do próprio navegador.
