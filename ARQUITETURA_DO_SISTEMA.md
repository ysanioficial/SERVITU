SERVITU — ARQUITETURA DO APLICATIVO

1. Objetivo

Definir como o aplicativo SERVITU será organizado e quais tecnologias serão utilizadas para conectar clientes e profissionais.

2. Plataformas

- Aplicativo para Android.
- Aplicativo para iPhone (iOS).
- Painel administrativo pela internet.

3. Tecnologias previstas

- React Native para desenvolver o aplicativo.
- Expo para facilitar o desenvolvimento.
- TypeScript como linguagem de programação.
- Supabase para banco de dados, autenticação e armazenamento.
- PostgreSQL como banco de dados.
- Google Maps ou Mapbox para localização e mapas.
- Notificações para avisar sobre solicitações e mensagens.

4. Tipos de usuários

O sistema terá três níveis:

- Cliente.
- Profissional.
- Administrador.

Uma mesma conta poderá ter perfil de cliente e profissional.

5. Estrutura principal

O aplicativo terá as seguintes áreas:

- Cadastro e login.
- Página inicial.
- Busca de serviços.
- Categorias.
- Lista de profissionais.
- Mapa de localização.
- Perfil do profissional.
- Solicitações de serviço.
- Orçamentos.
- Conversas e mensagens.
- Histórico de serviços.
- Avaliações.
- Configurações.

6. Banco de dados

O banco de dados deverá armazenar:

- Usuários.
- Perfis de clientes.
- Perfis profissionais.
- Categorias.
- Serviços.
- Fotos dos serviços.
- Localização e áreas de atendimento.
- Disponibilidade dos profissionais.
- Solicitações.
- Orçamentos.
- Conversas.
- Mensagens.
- Avaliações.
- Notificações.
- Denúncias.

7. Segurança

- Proteger senhas e dados pessoais.
- Controlar o acesso de cada tipo de usuário.
- Utilizar políticas de segurança no banco de dados.
- Respeitar a LGPD.
- Permitir denúncias e bloqueios.
- Manter registros das ações administrativas.

8. Localização

O cliente poderá informar sua localização por GPS ou endereço manual.

O aplicativo deverá encontrar profissionais que atendam na região escolhida.

O lançamento inicial será em Brasília e região.

9. Funcionamento dos serviços

- O cliente escolhe um profissional.
- Envia uma solicitação.
- O profissional recebe a solicitação.
- O profissional poderá aceitar, recusar ou enviar orçamento.
- O cliente poderá conversar com o profissional.
- O serviço poderá ser acompanhado pelo aplicativo.
- Após a conclusão, o cliente poderá avaliar o profissional.

10. Pagamentos

Na primeira versão, os pagamentos serão combinados diretamente entre cliente e profissional.

O aplicativo não receberá nem armazenará pagamentos nesta etapa.

11. Administração

O painel administrativo permitirá:

- Gerenciar usuários.
- Gerenciar profissionais.
- Gerenciar categorias.
- Analisar denúncias.
- Moderar conteúdos.
- Acompanhar solicitações.
- Consultar indicadores do aplicativo.

12. Expansão futura

O sistema deverá permitir adicionar novas categorias, funcionalidades e cidades sem precisar reconstruir todo o aplicativo.
