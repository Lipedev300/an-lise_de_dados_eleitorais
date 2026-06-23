# projeto de análise de dados eleitorais

Este projeto compreende uma análise de dados para o setor de eleições, especificamente do ano de 2022.
Neste projeto, foram contemplados as características principais dos eleitores, como gênero, estado civil, unidade da federação, deficiência, etc.

# variáveis principais do dataset usadas nessa análise

DS_GENERO: gênero do eleitor (feminino, masculino).
DS_ESTADO_CIVIL: estado civil do eleitor (solteiro, casado).
SG_UF: sigla do estado do Brasil de onde o eleitor está votando (São Paulo, Santa Catarina, etc).
NM_MUNICIPIO: nome do município de onde o eleitor está votando (Salvador, Florianópolis, etc).
QT_ELEITORES_DEFICIENCIA: quantidade de eleitores que possuem alguma deficiência, seja ela física ou mental.
QT_ELEITORES_BIOMETRIA: quantidade de eleitores que usaram a biometria na hora da votação.
QT_ELEITORES_PERFIL: quantidade de eleitores que pertencem a um perfil específico.


# como rodar o projeto

Para rodar o projeto, siga os seguintes passos:

1. Clone este repositório, e navegue com o terminal até ele.
2. Baixe o dataset em formato CSV nesse link e o salve na mesma pasta onde está o projeto clonado:

https://drive.google.com/file/d/1WnTNXntGKTu1eh8s4GISYF0vvTOo5vry/view?usp=sharing

3. Crie um ambiente virtual com o comando "python -m venv venv".
4. Com o ambiente virtual criado, ative com o comando "source venv/Scripts/activate", se estiver no linux. Independente do sistema operacional, é recomendado usar o terminal git bash. Observação: às vezes ao criar o ambiente, o nome da pasta pode vir como ".venv" ao invés de apenas "venv".
5. Com o ambiente ativo, rode pip install para instalar as dependências. Para este projeto, de dependência apenas existe o pandas.
6. Com tudo instalado, abra o arquivo .ipymb.
7. Pressione ctrl+shift+p para abrir a paleta de comandos.
8. Digite "notebook: run all" para rodar todas as células. Pronto!