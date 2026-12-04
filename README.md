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

- HTML estático (arquivo único `index.html`)
- [Tailwind CSS](https://tailwindcss.com) via CDN
- Ícones [Lucide](https://lucide.dev) v1 (o ícone do Instagram é um SVG próprio, pois a v1 removeu ícones de marcas)
- Embed do Cal.com para a agenda
- Deploy na [Vercel](https://vercel.com)

## Rodando localmente

Não há etapa de build. Basta abrir o `index.html` no navegador ou servir a pasta:

```bash
python3 -m http.server 8000
# depois acesse http://localhost:8000
```

## Estrutura

```
.
├── index.html   # página completa
├── danilo.png   # foto do profissional (também usada como favicon e prévia de compartilhamento)
└── README.md
```
