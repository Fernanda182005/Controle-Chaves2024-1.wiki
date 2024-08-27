# 1. Introdução
## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto Escola-X, desenvolvido nas disciplinas de Métodos de Desenvolvimento de Software e Gestão de Portfólios e Projetos de Software, que possui como cliente e principal a diretoria da escola CEM 01 do Gama.

## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.
## 2. Visão dos Casos de Uso





![Diagramas casos de uso drawio](https://github.com/Fernanda182005/Controle-Chaves2024-1/assets/163913179/32c45ad7-dbaf-4464-8d49-2d8dafdfd69d)

## 2.1 Atores de Casos de Uso
Ator |Descrição
|----|------------|
|Usuário|É o perfil comum de acesso ao sistema;alunos e terceirizados.|
|Servidor|Docentes e Técnicos Administrativos.|
|Vigilantes|Perfil responsável por gerenciar posse das chaves.|

## 2.2 Descrições de Casos de Uso
Caso de uso|Descrição|
|----------|----------|
|Solicitar Autorização|	Soliciatar a Autorização da posse de uma chave.|
|Consultar a posse da chave|Consultar com quem está a chave.|
|Cadastrar posse da chave.|Para registrar com quem está a chave.|
| Retirar  posse da chave|Registrar a entrega da chave.|
|Manter a chave|Cadastar e alterar os dados das chaves.|
|Autorizar posse da chave|Autorizar a liberação da chave.|
|Transferir posse da chave|Fazer a transferência para outro usuario.|

# 3. Visão Lógica
## 3.1 Classes
![Diagramas de Classes - versao2 drawio]
![Diagrama APS drawio](https://github.com/user-attachments/assets/20fa18f2-0b73-43f2-b9cf-c235847be50f)

### 3.2 Colaboração entre Classes
* O objetivo deste tópico é apresentar as principais colaboração entre as classes para executar suas funções dentro do sistema.


## ## 3.2.1 Cartão CRC

![APS](https://github.com/user-attachments/assets/8fbecff5-abf4-4cd7-9c38-3654f0d7fa71)



### 3.2.2 Lógica das Responsabilidades
**Classes**: Posse
**Responsabilidades**: cadastrar() - Cadastrar a posse de uma chave de uma chave.
- Verificar se o usuario existe. 
- Criar um objeto usuario com a matricula passada. 
- Verificar se a chave(codígo) existe.
- Criar objeto chave.
- Verificar se a chave está disponível.
- Verificar se o usuario tem autorização.
- Validar usuario com senha.
- Add data de entrega da chave.
- Mudar a Chave para indisponível.



**Responsabilidades**: devolver() - Retirar a posse de uma chave de um usuario.
- Verificar a chave informada.
- Cadastrar a data de devolução da chave.
- Mudar a chave para disponivel.


**Responsabilidades**: pesquisar() - Pesquisar a posse de uma chave.
- Se uma chave foi informada, verificar se a chave existe.
- Exibir  os dados do Usuário que esta com a chave.
- Caso contrário, se um usuário for informado, verificar se esse usuário existe.
- Exibir os dados da chave que está de posse do usuário.


**Responsabilidades**: emAberto() - Listar todas as chaves devolvidas.
- Filtrar as posses que não tem data de devolução registradas.
- Mostrar as posses em aberto.


**Responsabilidades**: notificar() - Gerar notificação para todos os usuários que não devolveram as chaves.
- Mostrar todas as posses em aberto.
- Notificar os usuaŕios sobre a devolução da chave.


**Responsabilidades**: transferir() - Transferir a posse de uma chave para outro usuário.
- Certifique-se que a chave está sobre a posse do usuário.
- Garantir a tranferencia posse da chave para o usuário. 
- Alterar a posse da chave para o novo usuário.
- Notificar o novo usuário sobre a trnsferencia da chave.

