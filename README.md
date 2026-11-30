# Canção Nova Projetos

Aplicação para planejar e acompanhar projetos da Canção Nova em um único arquivo HTML.

## Recursos

- Planejamento com 11 etapas, responsáveis, e-mails, prazos, status e links para documentos.
- Cadastro de áreas envolvidas, equipes e contatos.
- Gestão financeira com orçamento, hospedagem por pessoa, transporte, despesas individuais e adicionais, e pagamentos.
- Relatórios e exportações em CSV, PDF para impressão e Word.
- Envio de atualizações por e-mail como rascunho no programa de e-mail configurado.
- Importação e exportação de todos os projetos em JSON.
- Salvamento dos projetos no armazenamento local do navegador.
- Tela de senha de entrada.

## Como usar

Baixe o arquivo index.html e abra-o em um navegador atualizado. Os projetos ficam salvos no navegador e dispositivo utilizados. Exporte regularmente um arquivo JSON para manter uma cópia de segurança ou transferir os projetos para outro dispositivo.

## Acesso e privacidade

A tela de senha é uma barreira básica de conveniência no próprio navegador. Como esta aplicação é um HTML estático e o repositório é público, ela não oferece autenticação segura: o código pode ser inspecionado ou contornado. Não use essa tela para proteger informações confidenciais. Para controle de acesso real, é necessário hospedar a aplicação com autenticação no servidor e manter o repositório privado quando apropriado.

Os dados dos projetos permanecem no armazenamento local do navegador; não são enviados automaticamente ao GitHub.

## E-mail

A aplicação prepara mensagens para abrir no aplicativo de e-mail do usuário. O formulário SMTP guarda apenas parâmetros de referência no dispositivo e não envia mensagens diretamente. Envio automático exige um serviço de backend seguro.

## Desenvolvimento

Não há processo de compilação. HTML, CSS e JavaScript estão no próprio index.html.
