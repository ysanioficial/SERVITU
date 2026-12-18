# SERVITU — BANCO DE DADOS

## 1. Objetivo

Organizar os dados necessários para o funcionamento do aplicativo SERVITU, conectando clientes e profissionais de serviços.

## 2. Usuários

O sistema terá cadastro de usuários com:
- Nome completo.
- E-mail.
- Telefone.
- Senha protegida.
- Foto de perfil.
- Data de cadastro.

Uma mesma conta poderá ter perfil de cliente e de profissional.

## 3. Perfil do cliente

O perfil do cliente armazenará:
- Nome.
- Telefone.
- Foto.
- Endereços cadastrados.
- Histórico de solicitações.
- Avaliações realizadas.

## 4. Perfil do profissional

O perfil profissional armazenará:
- Nome ou nome comercial.
- Telefone.
- Foto.
- Descrição dos serviços.
- Categorias de atuação.
- Preços ou necessidade de orçamento.
- Fotos do portfólio.
- Região de atendimento.
- Disponibilidade.
- Avaliações recebidas.

## 5. Categorias e serviços

O sistema permitirá cadastrar:
- Categorias.
- Subcategorias.
- Serviços.
- Descrições dos serviços.
- Fotos dos serviços.

Categorias iniciais:
- Reparos e manutenção.
- Casa e limpeza.
- Beleza e bem-estar.
- Pets.
- Instalação e tecnologia.
- Aulas particulares.
- Transporte e entregas.
- Eventos e festas.
- Serviços automotivos.
- Outras categorias.

## 6. Solicitações de serviços

Cada solicitação deverá registrar:
- Cliente responsável.
- Profissional escolhido.
- Serviço desejado.
- Descrição da necessidade.
- Endereço ou região.
- Data da solicitação.
- Status da solicitação.

## 7. Orçamentos

O sistema permitirá:
- Enviar orçamento ao cliente.
- Informar preço e descrição.
- Registrar a validade da proposta.
- Aceitar ou recusar orçamento.

O orçamento será enviado somente ao profissional escolhido pelo cliente.

## 8. Conversas e mensagens

Cada solicitação poderá ter uma conversa entre cliente e profissional.

As mensagens deverão registrar:
- Remetente.
- Destinatário.
- Conteúdo.
- Data e horário.
- Solicitação relacionada.

## 9. Avaliações

Após a conclusão de um serviço, o cliente poderá avaliar o profissional.

Cada avaliação terá:
- Nota.
- Comentário.
- Data.
- Cliente responsável.
- Serviço relacionado.

## 10. Notificações

O sistema poderá enviar notificações sobre:
- Novas solicitações.
- Respostas dos profissionais.
- Orçamentos recebidos.
- Novas mensagens.
- Alterações no status do serviço.

## 11. Administração

O painel administrativo permitirá:
- Gerenciar usuários.
- Gerenciar profissionais.
- Gerenciar categorias.
- Moderar avaliações.
- Analisar denúncias.
- Acompanhar solicitações.

## 12. Segurança e privacidade

- Proteger dados pessoais.
- Controlar permissões de acesso.
- Respeitar a LGPD.
- Proteger conversas e informações privadas.
- Manter registros das ações administrativas.

## 13. Regras de funcionamento

- O cadastro profissional será gratuito no lançamento.
- O pagamento será combinado diretamente entre cliente e profissional.
- O aplicativo não processará pagamentos nesta primeira versão.
- Somente serviços concluídos poderão receber avaliações.
- O cliente escolherá o profissional para quem deseja enviar a solicitação.

## 14. Tecnologia prevista

- Banco de dados PostgreSQL.
- Supabase para autenticação e armazenamento.
- Controle de acesso aos dados.
- Suporte a localização geográfica.
- Aplicativos Android e iOS.

## 15. Expansão futura

A estrutura deverá permitir adicionar novas categorias, serviços e funcionalidades sem precisar reconstruir todo o banco de dados.
