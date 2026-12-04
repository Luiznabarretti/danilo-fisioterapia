# Danilo Nabarretti | Fisioterapia Desportiva

Site institucional (landing page) do fisioterapeuta **Danilo do Prado Nabarretti** (CREFITO 449469-F), com atendimento domiciliar em Mogi das Cruzes - SP.

🔗 **Site no ar:** https://danilo-fisioterapia.vercel.app

## Conteúdo

- Apresentação e especialidades (Fisioterapia Desportiva, Terapia Manual, Recovery Muscular)
- Como funciona o atendimento domiciliar e área de cobertura
- Agendamento online integrado ao [Cal.com](https://cal.com/danilo-nabarretti/30min)
- Contato via WhatsApp e Instagram
- Perguntas frequentes

## Tecnologias

- HTML estático (página única `index.html`)
- [Tailwind CSS](https://tailwindcss.com) v3, compilado no build (gera `styles.css` só com as classes usadas)
- Ícones [Lucide](https://lucide.dev) v1 (o ícone do Instagram é um SVG próprio, pois a v1 removeu ícones de marcas)
- Embed do Cal.com para a agenda
- Dados estruturados schema.org (`Physiotherapy`) para o Google
- [Vercel Web Analytics](https://vercel.com/docs/analytics)
- Deploy automático na [Vercel](https://vercel.com) a cada push na `main`

## Rodando localmente

Requer [Node.js](https://nodejs.org) 18 ou mais recente.

```bash
npm install
npm run dev                 # gera styles.css e recompila a cada alteração no index.html
python3 -m http.server 8000 # em outro terminal; depois acesse http://localhost:8000
```

Para gerar a versão final (a mesma que a Vercel publica) na pasta `dist/`:

```bash
npm run build
```

## Estrutura

```
.
├── index.html           # página completa
├── danilo.png           # foto do profissional (também favicon e prévia de compartilhamento)
├── src/input.css        # entrada do Tailwind
├── tailwind.config.js   # cores da marca (brand) e arquivos escaneados
├── package.json         # scripts de build/dev
├── vercel.json          # diz à Vercel para rodar o build e publicar a pasta dist/
└── README.md
```

> Ao adicionar classes novas do Tailwind no `index.html`, não é preciso fazer nada além do commit: a Vercel recompila o CSS a cada deploy.
