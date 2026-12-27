# Backend — Caso de Uso 1: Monitoramento de Energia e Tráfego Wi-Fi

**Java 17 · Spring Boot 4.0.6 · MQTT · InfluxDB · Neo4j**

Este repositório integra o primeiro caso de uso do TCC sobre IoT integrado a bancos de dados de séries temporais e bancos orientados a grafos no IF Goiano – Campus Urutaí.

## Objetivo

Receber e processar dados produzidos pelos dispositivos IoT do primeiro caso de uso, relacionados ao monitoramento de energia elétrica e à captura de metadados do tráfego Wi-Fi. O backend faz parte da camada de integração entre as mensagens MQTT, os dados de aplicação e os mecanismos de armazenamento.

## Contexto da arquitetura

O fluxo geral considerado no TCC é:

```text
ESP32 / sensores
      |
      v
 MQTT broker
      |
      v
 Aplicação backend
   |           |
   v           v
InfluxDB     Neo4j
```

O InfluxDB é utilizado para armazenar medições e eventos com referência temporal. O Neo4j representa relações entre entidades, como dispositivos, sensores, ambientes e locais. A associação entre os dados depende dos identificadores e das regras implementadas na aplicação.

## Dados do caso de uso

O primeiro caso de uso contempla duas frentes:

- **Energia elétrica:** leituras obtidas por ESP32 e PZEM-004T, como tensão, corrente, potência, energia acumulada, frequência e fator de potência.
- **Tráfego Wi-Fi:** metadados capturados por ESP32 em modo promíscuo, como RSSI, canal, tamanho do quadro e informações de endereçamento disponíveis.

Os campos efetivamente aceitos, os tópicos consumidos e as rotas REST devem ser conferidos na implementação do projeto, pois precisam corresponder aos firmwares produtores.

## Tecnologias da arquitetura

| Tecnologia | Versão / dependência | Papel |
| --- | --- | --- |
| Java | 17 | Linguagem e ambiente de execução |
| Spring Boot | 4.0.6 | Aplicação back-end e APIs REST |
| Eclipse Paho | 1.2.5 | Cliente MQTT |
| InfluxDB Java Client | 6.6.0 | Acesso ao banco de séries temporais |
| Spring Data Neo4j | Gerenciada pelo Spring Boot | Persistência e consulta de grafos |
| ModelMapper | 3.0.0 | Mapeamento de objetos |
| Springdoc OpenAPI | 3.0.1 | Documentação interativa da API |
| Maven Wrapper | Incluído no repositório | Build e execução |

Versões declaradas em [pom.xml](pom.xml).

## Configuração e execução

**Pré-requisitos:** JDK 17, acesso a um broker MQTT e instâncias autorizadas do InfluxDB e do Neo4j.

As propriedades da aplicação encontram-se em `src/main/resources/application.properties`. Configure os valores para o seu próprio ambiente, preferencialmente em um arquivo de configuração externo que não seja versionado.

| Grupo | Propriedades |
| --- | --- |
| MQTT | `mqtt.broker`, `mqtt.client-id`, `mqtt.topics`, `mqtt.qos` |
| InfluxDB | `influx.url`, `influx.org`, `influx.bucket`, `influx.token` |
| Neo4j | `spring.neo4j.uri`, `spring.neo4j.authentication.username`, `spring.neo4j.authentication.password` |

Não reutilize tokens ou senhas de terceiros e não publique credenciais reais. As configurações sensíveis devem ser definidas localmente em um ambiente autorizado.

O projeto inclui o Maven Wrapper. Após configurar os serviços, execute na raiz:

**Linux/macOS**

```bash
./mvnw spring-boot:run
```

**Windows (PowerShell)**

```powershell
.\mvnw.cmd spring-boot:run
```

Para executar a suíte de testes disponível:

```bash
./mvnw test
```

No Windows, utilize `.\mvnw.cmd test`. Testes que dependem dos serviços externos exigem os respectivos ambientes de teste configurados.

## Relação com os outros repositórios

- [Firmware de monitoramento de energia](https://github.com/josevictoraraujorojas/pzem-caso-uso1)
- [ESP32 sniffer Wi-Fi](https://github.com/josevictoraraujorojas/sniffer-caso-uso-1)
- [Receptor serial e publicador MQTT](https://github.com/josevictoraraujorojas/sniffer-receptor-caso-uso-1)

## Observação

Este README apresenta o papel arquitetural do repositório no TCC. Para documentar com precisão endpoints, classes, variáveis de ambiente e comandos de execução específicos, essas informações devem ser alinhadas aos arquivos presentes na versão atual do código.

## Documentação da API (Swagger / OpenAPI)

Após iniciar a aplicação, acesse a documentação interativa:

- **Swagger UI:** http://localhost:8080/swagger-ui/index.html
- **Especificação OpenAPI (JSON):** http://localhost:8080/v3/api-docs

Se a aplicação estiver configurada em outra porta, substitua `8080` pela porta utilizada. O Springdoc identifica os endpoints dos controllers e gera os esquemas dos DTOs usados como parâmetros e respostas.

## Projeto relacionado

Este repositório é parte da arquitetura IoT híbrida avaliada no TCC. Consulte também o [outro caso de uso](https://github.com/josevictoraraujorojas/caso-de-uso-2) para conhecer a aplicação da mesma proposta em um cenário diferente.
