# Projeto de Avaliação de qualidade de dados de biodiversidade

Estudos na área de ecologia e conservação da biodiversidade são baseados em observações da natureza. Para que tais estudos sejam realizados, normalmente é necessário utilizar uma grande quantidade de dados de ocorrência em grandes escala geográfica e temporal.
Informações, tais como: taxonomia da espécie, data, hora, local, nome comum, coleção a que pertence, entre outras, são registradas e armazenadas como metadados e distribuídas em diferentes portais.
Este pacote dispõe de ferramentas escritas em linguagem de programação Python que fornecem uma análise referente a qualidade de dados sobre biodiversidade.

## Objetivo
Análise descritiva de dados de ocorrência fornecido pelo [Portal da Biodiversidade] (https://portaldabiodiversidade.icmbio.gov.br/portal/), com base na qualidade dos dados. 


## Sobre os dados
Dados de ocorrência são definidos a partir de uma observação individual de um animal ou planta, para essa observação muitas informações podem ser registradas, tais como, taxonomia da espécie, data, hora, local (lat/log), nome comum, coleção a que pertence, entre outros. Para esse projeto foi escolhido os dados de ocorrência, para uso público, em formato CSV fornecidos pelo Portal da Biodiversidade. 

## Baixando o pacote

Para utilizar uma função presente no pacote:

Primeiro passo:
* `pip install -i https://test.pypi.org/simple/ qualidadedados`
* `pip install opencage` (Pacote utilizado na classe)

De qualidadedados importe qualidade_dados:

`from qualidadedados import qualidade_dados`

Para utilizar a função desejada:

`qualidade_dados.QualidadeDados().funçãodesejada()`

## Funções disponíveis

**Função dadosFaltantesPorColuna** - Método que retorna a média de dados faltantes por coluna contidas no Database analisado. Deve ser implementado com: <objeto>.transformToDictList(), e em seguida: <objeto>.dadosFaltantesPorColuna().


**Função nivelTaxonomico** - Identifica até qual nível taxônomico a ocorrência foi identificada.
Seis campos definem a espécie: Filo;Classe;Ordem;Familia;Genero;Especie do mais genérico (Filo) para o mais específico (Especie), é comum que em alguns casos, o preenchimento pare em família ou genêro por exemplo.

**Função filtro_estados** - Filtra o número de ocorrências dado como entrada a sigla do estado.

**Função filtro_especie** - Filtra a categoria de ameaça dado como entrada o nome de espécie (nome exato ou parte do nome).

**Função verificarCoordenadas** - Cria uma funcionalidade para avaliar se a informação de longitude e latitude corresponde a informação presente na localização, utiliza o Geocode.


## Referências
[Portal da Biodiversidade](https://portaldabiodiversidade.icmbio.gov.br/portal/)

[Geocode](https://opencagedata.com/tutorials/geocode-in-python)