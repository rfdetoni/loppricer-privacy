# Política de Privacidade — LopPricer

**Última atualização:** 01 de dezembro de 2026  
**Versão da extensão abrangida:** LopPricer v0.2.2+

A extensão **LopPricer** foi desenvolvida para auxiliar usuários do **LopFlow** a pesquisar e comparar preços públicos em marketplaces brasileiros diretamente no navegador, sem coleta oculta de dados, rastreamento ou envio de informações a servidores de terceiros controlados pelos desenvolvedores da extensão.

---

## 1. Dados tratados pela extensão

Ao utilizar o LopPricer mediante ação explícita do usuário (clique em **Buscar** ou consulta iniciada na tela **Produtos** do LopFlow), a extensão processa apenas:

- **Termo de busca**: o texto informado pelo próprio usuário para consultar preços nos marketplaces selecionados.
- **Dados públicos visíveis de anúncios**: título do produto, preço atual, preço anterior (quando exibido), URL do anúncio, URL da imagem em miniatura, nome da loja e informações resumidas de envio/garantia lidas nas abas abertas durante a pesquisa.
- **Preferências locais da extensão**: lista de marketplaces selecionados, opção de exibir resultados parciais, opção de manter abas abertas caso algum site solicite login e a origem configurada da sua instância do LopFlow.

A extensão **não coleta** histórico geral de navegação, senhas, dados de cartão de crédito, conversas, e-mails pessoais nem dados de outras abas abertas que não tenham sido iniciadas pela busca do usuário.

---

## 2. Armazenamento e retenção

- **Preferências (`chrome.storage.local`)**: salvas exclusivamente no navegador local do usuário para manter sua seleção entre sessões.
- **Resultados temporários (`chrome.storage.session`)**: mantidos apenas na memória da sessão ativa do navegador e descartados automaticamente ao clicar em **Limpar** ou ao encerrar o navegador.
- **Nenhum servidor intermediário**: a extensão não possui backend próprio nem banco de dados na nuvem para armazenar pesquisas ou perfis de usuários.

---

## 3. Autenticação e integração com o LopFlow

- **Ponte integrada (`bridge.js`)**: atua apenas nas origens autorizadas do LopFlow (`http://localhost:4200`, `http://127.0.0.1:4200`, `http://lop.local` / `https://lop.local` (porta padrão ou 4200), `https://lopflow.com` e `https://lopflow.com.br` (com ou sem www)). Ela não lê cookies nem o token de autenticação (`lopflow_token`) do LopFlow; apenas devolve à aba do LopFlow os anúncios públicos encontrados na pesquisa.
- **Painel / Popup avulso**: quando o usuário solicita salvar um produto no LopFlow, a verificação de sessão e o envio do item ocorrem diretamente dentro da aba do LopFlow já aberta pelo usuário, somente para o endereço do LopFlow configurado por ele.
- **Sessão nos marketplaces**: a extensão utiliza a sessão normal do navegador nos sites consultados e não armazena credenciais desses sites. Caso algum marketplace solicite login ou verificação humana (`CAPTCHA` / verificação de conta), a extensão interrompe a leitura automática e sinaliza ao usuário para concluir manualmente, caso deseje.

---

## 4. Permissões solicitadas e finalidade

| Permissão / Escopo | Finalidade exclusiva |
| :--- | :--- |
| `tabs` | Abrir as abas de busca dos marketplaces selecionados em segundo plano, acompanhar carregamento e fechá-las ao concluir. |
| `scripting` | Ler na página de resultado aberta os dados públicos de anúncios (título, preço, link, imagem) ou executar o envio no contexto da aba LopFlow quando clicado pelo usuário. |
| `storage` | Guardar localmente as preferências do usuário (`local`) e o estado temporário da busca atual (`session`). |
| `sidePanel` | Permitir abrir o painel do LopPricer fixado na barra lateral do navegador. |
| `host_permissions` | Acesso estrito apenas a `mercadolivre.com.br`, `shopee.com.br`, `amazon.com.br`, `magazineluiza.com.br`, `kabum.com.br` e `localhost:4200` / `127.0.0.1:4200`, `lop.local`, `lopflow.com` / `lopflow.com.br` (inclusive www, HTTPS nos domínios públicos). A extensão não solicita permissão `<all_urls>`. |

---

## 5. Compartilhamento de dados e terceiros

- **Não vendemos, alugamos ou compartilhamos dados** com anunciantes, corretores de dados ou serviços de analytics.
- **Zero telemetria e zero anúncios**: não há scripts de rastreamento, pixels ou SDKs de terceiros embarcados na extensão.
- As requisições de busca acontecem diretamente do navegador do usuário para os marketplaces selecionados por ele na checklist e estão sujeitas às respectivas políticas de privacidade de cada marketplace.

---

## 6. Controle do usuário e exclusão de dados (LGPD)

Em conformidade com a Lei Geral de Proteção de Dados (Lei nº 13.709/2018 — LGPD):

- Você pode apagar os resultados da sessão a qualquer momento pelo botão **Limpar** no painel da extensão.
- Você pode desativar qualquer marketplace na checklist a qualquer momento.
- Você pode remover integralmente todos os dados armazenados localmente desinstalando a extensão em `chrome://extensions` (ou `edge://extensions`).

---

## 7. Contato

Dúvidas, solicitações ou relatos relacionados à privacidade desta extensão podem ser registrados publicamente no canal de suporte do projeto:  
**GitHub Issues:** <https://github.com/rfdetoni/loppricer-privacy/issues>

---

## English Summary (Store Review Reference)

**LopPricer** is a Manifest V3 browser extension for price comparison across Brazilian marketplaces (`mercadolivre.com.br`, `shopee.com.br`, `amazon.com.br`, `magazineluiza.com.br`, `kabum.com.br`) with optional integration into the user's LopFlow instance (`localhost:4200` / `127.0.0.1:4200`, `lop.local`, `lopflow.com` / `lopflow.com.br` (including www, HTTPS for public domains)).

- **No remote collection, analytics, or ads**: LopPricer operates strictly locally in the user's browser and does not transmit search queries or browsing history to any extension-developer server.
- **Local storage only**: user marketplace preferences are saved locally in `chrome.storage.local`, and temporary search results are held only in `chrome.storage.session`.
- **Scoped permissions**: uses `tabs`, `scripting`, `storage`, `sidePanel`, and host permissions strictly limited to the five supported marketplaces and LopFlow local origins (no `<all_urls>`).
- **Explicit user action**: products are sent to LopFlow only when the user explicitly clicks to save an item.
- **Contact**: <https://github.com/rfdetoni/loppricer-privacy/issues>

