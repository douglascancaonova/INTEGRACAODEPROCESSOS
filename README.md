# Canção Nova Projetos

Sistema de planejamento e acompanhamento de projetos da Canção Nova, publicado como página estática no GitHub Pages.

**Acesso:** [https://douglascancaonova.github.io/INTEGRACAODEPROCESSOS/](https://douglascancaonova.github.io/INTEGRACAODEPROCESSOS/)

## Funcionalidades

- Painel geral com projetos cadastrados, andamento, conclusão, custos e alertas de prazo.
- Cadastro de projetos com código próprio, busca, objetivo, responsáveis e prazos.
- Planejamento em 11 etapas, com responsáveis, e-mails, status, datas, informações e links.
- Cadastro de áreas envolvidas com setor, nome, e-mail e observações.
- Plano de riscos com descrição, responsável, prevenção, contingência, status e prazo.
- Módulo financeiro com orçamento, hospedagem por pessoa e quantidade de pessoas, transporte, despesas individuais (incluindo CPF), despesas adicionais e pagamentos com forma, parcelas e observações.
- Exportações em CSV, PDF para impressão e DOCX, incluindo o resumo financeiro detalhado, identidade visual Canção Nova, datas no formato dia/mês/ano e links clicáveis quando aplicável.
- Importação e exportação de todos os projetos em JSON para cópia de segurança ou transferência.
- Resumo por e-mail preparado como rascunho no aplicativo de e-mail do usuário. A página não envia e-mail diretamente por SMTP.
- Assistente Gemini para consultar e resumir os dados de projetos carregados, quando o backend seguro estiver configurado.

## Dados e armazenamento

Os projetos são gravados no Supabase e não no repositório GitHub. Os arquivos JSON exportados são cópias de segurança manuais e podem conter informações dos projetos; guarde-os em local apropriado.

O contador de tokens e requisições do assistente Gemini é local ao navegador. Ele ajuda a acompanhar o uso feito pela aplicação, mas não representa a cota oficial. Os limites reais de uso são administrados no Google AI Studio.

## Configuração e segurança

A aplicação usa Supabase para autenticação e acesso aos dados. O acesso aos projetos deve permanecer protegido pelas políticas de autorização e Row Level Security configuradas no banco.

A página do GitHub Pages é composta por código HTML, CSS e JavaScript entregue ao navegador. Portanto, qualquer senha ou chave colocada diretamente no HTML pode ser visualizada por quem inspecionar o código. A chave pública/publicável do Supabase pode ser usada no cliente quando as políticas do banco estiverem configuradas corretamente. **Nunca coloque a chave service role do Supabase, a chave do Gemini ou credenciais SMTP no HTML, no GitHub ou no armazenamento do navegador.**

Para habilitar o assistente Gemini, é necessário configurar a chamada no backend (por exemplo, uma Supabase Edge Function), guardar a chave Gemini como segredo no servidor e restringir quem pode usar a função. Salvar uma chave Gemini em um campo no navegador não torna a chave secreta e não habilita envio seguro por si só.

O envio automático de e-mails também exige um backend seguro. A função atual apenas prepara uma mensagem para o usuário revisar e enviar pelo aplicativo de e-mail configurado.

## Publicação

O site é servido pelo GitHub Pages. Não há etapa de compilação: o arquivo HTML contém a interface, os estilos e a lógica do cliente. Alterações publicadas no branch configurado do GitHub Pages atualizam o site após a implantação do GitHub.
