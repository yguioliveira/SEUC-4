# SEUC-4

Sistema de monitoramento de pressão hidrodinâmica desenvolvido em Python, responsável por processar leituras, classificar condições operacionais e emitir alertas automáticos para situações críticas.

O projeto simula o funcionamento de um sistema de supervisão industrial, realizando ajustes nos valores recebidos, identificando zonas de operação e interrompendo o processo quando condições perigosas são detectadas.

## Funcionalidades

### Processamento das leituras

- Registro de múltiplas leituras de pressão;
- Ajuste automático dos valores conforme regras estabelecidas;
- Armazenamento e processamento dos dados coletados.

### Classificação automática

As leituras ajustadas são classificadas em três zonas operacionais:

- Zona Verde: operação dentro dos parâmetros ideais;
- Zona Amarela: condição de atenção;
- Zona Vermelha: condição crítica.

### Alertas automáticos

- Identificação de risco de cristalização do fluido;
- Emissão de alertas para leituras abaixo do limite seguro;
- Contabilização do número total de alertas emitidos.

### Tratamento de falhas críticas

- Monitoramento de leituras consecutivas na Zona Vermelha;
- Travamento automático do sistema após duas ocorrências consecutivas;
- Interrupção preventiva do processamento para preservar a integridade operacional.

### Estatísticas finais

Ao final da execução, o sistema apresenta:

- Quantidade de leituras em cada zona;
- Total de alertas de cristalização;
- Média das pressões ajustadas;
- Menor pressão registrada;
- Percentual de leituras classificadas na Zona Verde;
- Percentual de leituras realizadas antes do travamento do sistema (quando aplicável).

## Exemplo de execução

Com 6 leituras previstas e as entradas 150, 100, 240 e 240, o sistema trava na quarta. Resumo exibido:

```text
Leituras na Zona Verde: 1
Leituras na Zona Amarela: 1
Leituras na Zona Vermelha: 2
Alertas de cristalizacao: 1
Media das pressoes ajustadas: 189.60 UPCs
Menor pressao registrada: 100.00 UPCs
% na Zona Verde: 25.00%
Percentual de leituras realizadas: 66.67%
```

## Regras implementadas

### Ajuste da pressão

- Valores acima de **150 UPCs** recebem ajuste de **+8%**;
- Valores iguais ou inferiores a **150 UPCs** recebem ajuste de **-4%**.

### Classificação das zonas

| Faixa de pressão ajustada            | Classificação |
| ------------------------------------ | ------------- |
| 120 a 180 UPCs                       | Zona Verde    |
| 181 a 250 UPCs ou abaixo de 120 UPCs | Zona Amarela  |
| Acima de 250 UPCs                    | Zona Vermelha |

### Alerta de cristalização

O alerta é emitido quando a pressão ajustada fica abaixo de **120 UPCs**, indicando risco de cristalização do fluido.

### Travamento do sistema

O sistema é encerrado automaticamente após o registro de **duas leituras consecutivas na Zona Vermelha**.

## Tecnologias utilizadas

- Python 3
- Bibliotecas padrão do Python:
  - `os`
  - `time`

## Como executar

1. Clone este repositório:

```
git clone https://github.com/yguioliveira/SEUC-4.git
```

2. Acesse a pasta do projeto:

```
cd SEUC-4
```

3. Execute o programa:

```
python main.py
```

## Contexto acadêmico

Projeto desenvolvido como atividade acadêmica do curso de Engenharia de Software da Pontifícia Universidade Católica de Campinas (PUC Campinas).

## Limitações

- É uma simulação acadêmica, sem ligação com sensores ou equipamentos reais.
- A menor pressão exibida é o valor informado, enquanto a média usa os valores ajustados.
- Entradas não numéricas encerram o programa.

## Licença

[MIT](LICENSE)
