# MAIS QUE IDEIAS

Site da **MAIS QUE IDEIAS**, de Laisa Brêda: psicanálise clínica on-line e programas de saúde mental, desenvolvimento humano e liderança para empresas.

**Produção:** https://mais-que-ideias.vercel.app

## Páginas

O site é uma página única com rotas por `#`:

| Rota | Página |
|---|---|
| `#` (início) | Home |
| `#para-voce` | Atendimento individual |
| `#encontrar-se` (ou `#metodo`) | Método ENCONTRAR-se |
| `#para-empresas` | Soluções para empresas |
| `#liderar-se` | Programa LIDERAR-se |
| `#metodos` | Métodos |
| `#projetos` | Projetos e conteúdos |
| `#graos` | Psicanálise em Grãos |
| `#sobre` | Sobre a Laisa |
| `#novidades` | Novidades |
| `#contato` | Contato (`#contato-voce`, `#contato-empresas`, `#contato-parcerias`, `#contato-outros` abrem a aba certa) |
| `#privacidade` | Privacidade e cookies |

Os temas de atendimento (`#ansiedade`, `#autoestima`, `#lutos` e outros) abrem o cartão do tema na página Para você.

## Estrutura

```
index.html        página completa (HTML, CSS e JS embutidos)
img/              fotos, ícones da marca (img/ic) e vídeos
  topo.mp4        vídeo do topo da home (modelo Oficial)
  labirinto.mp4   vídeo do labirinto (Encontrar-se)
compartilhar.jpg  imagem de prévia para redes e WhatsApp
favicon*.png/svg  ícones da aba
robots.txt, sitemap.xml
```

O site tem três estilos visuais no seletor do canto inferior esquerdo: Moderno, Futurista e **Oficial**, que é o modelo em uso. A rolagem suave usa Lenis 1.1.20.

## Como publicar

O `index.html` é gerado a partir do modelo de trabalho (`template.html` + `build.py`), que fica fora deste repositório. Depois de gerar:

1. Copiar os arquivos gerados para este repositório e fazer o commit.
2. Publicar na Vercel a partir da pasta do site:

```
npx vercel deploy --prod --yes --name mais-que-ideias
```

O GitHub Pages está desligado. A produção fica só na Vercel.

## Pendências de conteúdo

- Link da agenda do Google para o alinhamento inicial gratuito
- Endereços do Spotify dos dois podcasts
- Vídeo de apresentação do Psicanálise em Grãos (YouTube)
- LinkedIn da empresa e pessoal
- Envio dos formulários de contato (hoje só validam e mostram a confirmação)
- Depoimentos e novidades, ocultos até haver conteúdo
