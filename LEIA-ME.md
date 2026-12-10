# LP — Nailton P. Santos Advocacia (Direito de Trânsito)

## Arquivos
- `index.html` — página principal, autocontida (imagens em base64, sem dependências externas além do Google Fonts).
- `redirect.html` — página de transição pós-formulário, com contagem regressiva e redirecionamento automático para o WhatsApp com a mensagem pré-preenchida. Marcada com `noindex`.

## ⚠️ Antes de publicar
Abra `index.html` e `redirect.html` e troque o número de WhatsApp placeholder:

```
5511900000000
```

- Em `index.html`: variável `WHATSAPP_NUMBER` dentro da tag `<script>`, perto do final do arquivo.
- Em `redirect.html`: valor padrão de `tel` dentro do `<script>`.

Formato esperado: `55` + DDD + número, sem espaços, traços ou parênteses (ex.: `5511987654321`).

## Ajustes da 2ª rodada
- Hero redesenhado: logo grande no topo, título mais curto ("Sua CNH em risco? Vamos resolver a tempo."), foto do Dr. Nailton agora num frame arredondado/orgânico (não mais full-bleed) com anel decorativo e badge da OAB.
- Cantos arredondados em cards, botões, imagens e no formulário — nada mais quadrado.
- Animação nos títulos (palavras entram com fade + leve rotação ao rolar a página) e blobs decorativos com flutuação sutil.
- Nova seção **"Áreas de atuação"** (serviços) com as 5 frentes + orientação inicial.
- Nova seção **"Diferenciais"** (atendimento direto, +8.000 processos, foco em SP, análise antes de prometer).
- FAQ: subtítulo movido para logo abaixo do título (coluna única, não mais ao lado).
- Logo do rodapé bem maior (64px de altura).
- **Formulário reduzido a Nome + WhatsApp**, como pedido. A situação que a pessoa clicou lá em cima continua sendo enviada junto na mensagem do WhatsApp (campo oculto) — se ela não clicar em nenhuma, vai como "Não especificada". Vale registrar: isso volta a ser parecido com o padrão nome+telefone das outras LPs, o que reduz um pouco a qualificação prévia do lead — troca consciente de fricção por volume, já que era esse o problema relatado.

## O que mudou em relação ao site atual (1ª rodada)
- **Formulário saiu do topo.** O hero agora pede uma decisão leve (escolher a situação), não nome+telefone+e-mail de cara — o formulário completo só aparece depois da autoridade e do FAQ, quando a pessoa já está mais convencida. Isso ataca diretamente o problema de baixo volume apesar da boa taxa de fechamento: menos fricção na entrada.
- **6 cenários da hierarquia pedida**, incluindo o novo "vendeu o veículo e não transferiu" (renúncia à propriedade), que não estava no site atual.
- **Clicar num cenário no topo pré-seleciona a situação no formulário final** e rola a página até lá — a pessoa não perde o contexto.
- **FAQ em accordion** (não bloco de texto) com as 6 perguntas que você indicou já existirem no site — escrevi as respostas com base no CTB (defesa prévia, prazos de 30 dias, prazo de 12 meses por reincidência, etc.), já que o conteúdo do accordion antigo não fica acessível via scraping estático. Se você tiver o texto já aprovado, me manda que eu substituo.
- **Sem liberação de veículo apreendido** — não entrou em nenhuma seção, como pedido.

## Sobre a cor
Ficou com o verde `#0C2119`, como você confirmou. O logo novo que você enviou é azul-marinho (`#192A48`) — para não chocar com o verde, usei uma versão do logo "revertida" (mesmo desenho, em tom claro) sobre os fundos escuros do site. Se quiser, também consigo gerar uma versão do site inteiramente na paleta azul-marinho do logo novo, ou os dois lado a lado para comparar.

## Deploy (GitHub + Vercel)
```bash
git init
git add index.html redirect.html
git commit -m "LP Nailton P. Santos - Direito de Transito"
git branch -M main
git remote add origin <URL_DO_SEU_REPO>
git push -u origin main
```
Depois é só importar o repositório na Vercel (Framework Preset: "Other" / sem build step) e apontar o domínio.

---

## Atualização: Supabase + painel de leads

**Arquivos:** `index.html` (LP), `redirect.html` (conversão Google + WhatsApp), `dashboard.html` (painel de leads, noindex).

- Projeto Supabase: **ADS BR CLIENTES**. Identificador do cliente nas tabelas: `site = nailton-transito`.
- `index.html` grava 1 linha em `lp_visits` por carregamento e 1 em `lp_leads` ao enviar o formulário (nome, whatsapp, origem, servico = situação escolhida). O redirecionamento não depende do Supabase (máx. 1,5 s de espera).
- `dashboard.html`: login **Admin** + senha. Lê só `site = nailton-transito` (RLS por `lp_acessos` / `pode_ver_site`). Publicar em rota própria, ex.: `/dashboard`.
- Trocar a senha do Admin: Supabase > Authentication > Users > `admin@nailton-transito.adsbr.internal`.
- Chave usada nas páginas é a **anon** (pública por desenho); a segurança vem do RLS (anon só insere, não lê).
