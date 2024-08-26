# 1. Introdução
## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto de controle das chaves, desenvolvido nas disciplinas de Analise e projeto de sistema, que possui como cliente e principal diretoria da escola.
# 1.2 Escopo
## Este artefato documenta assuntos relacionados a posse das chaves.
# 2. Visão dos Casos de Uso

![Diagrama caso de uso drawio (1)](https://github.com/luh2148/controle-chaves2024-1/assets/163914833/d996d589-fbc8-4e24-862e-1992ede43fbc)

## 2.1 Atores de Casos de Uso
|Ator|Descrição|
|----|---------|
|usuário|É o perfil comum de acesso ao sistema; alunos e terceirizado.|
|Servidor|Docente e Técnicos Administrativos.|
|Vigilante|Perfil responsável por gerenciar posse das chaves.|

# 2.2 Descrições de Casos de Uso
|Caso de Uso|Descrição|
|-----------|---------|
|UC01 -Solicitar autorização|Solicitar a autorização da posse da chave|
|UC02 - Consultar a posse da chave|ver com quem está a chave|
|UC03 - Cadrastrar posse da chave|cadrastar a entrega da chave pra um usuario|
|UC04 - Retirar posse da chave|Cadrastar a retirar posse da chave do usuario|
|UC05 - manter chave| cadrastar e alterar os dados da chave|
|UC06 - Transferir posse da chave|Passar a posse da chave pra outro usuario|
UC07 - Autorizar posse da chave|Autorizar a solicitação pra Liberar acesso da chave pra o usuario|
# 3. Visão Lógico
## 3.1 Classes
![TrabalhoChaves drawio](https://github.com/user-attachments/assets/7eba2bfe-317a-4b15-8337-1132a0773983)

## 3.2 Colaboracçao entre Classes
* O Objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sitema.

## 3.2.1 Cartão CRC
![luziele](https://github.com/user-attachments/assets/5174c2b6-25b7-4946-a454-71abbd4dde6d)

#3.2.2 Lógica das Responsabilidades

**Classe**: Posse
**Responsabilidade**s: cadrastar() - Cadastar a posse de uma chave para um usuário.
- Verificar se o usuário(matricula) existe.
- Criar objeto Responsabilidade**s: cadrastar() - Cadastar a posse de uma chave para um usúario.
- Verificar se a chave(código) existe.
- Criar objetivo chave.
- Verificar se a chave está disponível.
- Verificar se o usuário tem autorização.
- Add data de entrega da chave.
- Mudar a Chave para Indisponível.

**Responsabilidade**: devolver() - Retirar a posse de uma chave de um usuário.
- 

