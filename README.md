# BBS FarmaPro

**Sistema de gestão farmacêutica que funciona no navegador:** vendas, stock, validades e recibos numa única aplicação, instalável no telemóvel ou no computador.

Desenvolvido por **BBS Internet Cafe**.

## Funcionalidades

- **Ponto de venda** com categorias editáveis e vários métodos de pagamento.
- **Stock de medicamentos** com controlo de validades e alertas de stock mínimo.
- **Recibos e facturas** em talão térmico (58 mm e 72/80 mm) e em A4, com logótipo, NUIT e dados da farmácia.
- **PDF** para imprimir, descarregar ou partilhar (por exemplo, por WhatsApp).
- **Clientes e documentos:** facturas, cotações e recibos.
- **Relatórios** de vendas e de caixa, com saída em talão ou A4.
- **Equipa:** utilizadores com PIN e permissões por funcionário (o funcionário não apaga nem altera o que não deve).
- **Licenças** por empresa, com validação online e arranque sem ligação à internet depois de ativada.
- **Português e inglês.**
- **App instalável (PWA):** abre em ecrã inteiro e funciona no telemóvel, no tablet e no computador.

## Como usar

1. Abra **https://bbinter2026.github.io/farmapro/** no navegador (ou instale-a pelo menu "Instalar app" / "Adicionar ao ecrã principal").
2. Introduza o **código de licença** da sua farmácia.
3. Entre com o seu **utilizador e PIN**.

Não precisa de instalar nada no servidor: a aplicação é um único ficheiro `index.html`.

## Ficheiros

| Ficheiro | Para que serve |
|---|---|
| `index.html` | A aplicação completa |
| `manifest.webmanifest` | Nome, ícones e identidade da app instalada |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Ícones da app |
| `farmapro-og.png` | Imagem que aparece ao partilhar o link |
| `sw.js` | Service worker (cache e funcionamento offline) |

## Publicar no GitHub Pages

1. Envie os ficheiros acima para o repositório.
2. Em **Settings › Pages**, escolha o ramo (`main`) e a pasta (`/root`).
3. A aplicação fica disponível em `https://bbinter2026.github.io/farmapro/`.

> Depois de atualizar o `index.html`, aumente a versão da cache no `sw.js` para que os utilizadores recebam a versão nova.

## Tecnologia

HTML, CSS e JavaScript puros, num único ficheiro. Licenças e dados sincronizados com [Supabase](https://supabase.com).

## Contacto e suporte

Suporte e aquisição de licenças pelo botão **Suporte** dentro da aplicação (WhatsApp).

---

© BBS Internet Cafe. Todos os direitos reservados.
