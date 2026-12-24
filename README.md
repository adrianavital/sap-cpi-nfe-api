# Integrações em SAP Cloud Integration (CPI)

Portfólio de integrações no **SAP Integration Suite**: uma API que recebe NF-e em JSON ou XML, um consumo OData do SAP SuccessFactors e um consumo SOAP via WSDL.

> Projeto de estudo, desenvolvido em SAP BTP trial, com dados fictícios. As regras de cálculo são simplificadas e não servem para uso fiscal.

*English summary: SAP Cloud Integration portfolio. REST API that receives Brazilian e-invoices (NF-e) as JSON or XML, with XSLT, Groovy, Value Mapping, Data Store and API Management, plus an OData V2 integration with SAP SuccessFactors and a SOAP integration via WSDL. Study project built on SAP BTP trial.*

## Integrações

| Integração | Protocolos | O que demonstra |
|---|---|---|
| **API de NF-e** | HTTPS, JSON, XML | XSLT, Groovy, Value Mapping, Data Store, Router, tratamento de erros, API Management |
| **[SuccessFactors Employee Central](integracoes-sap/successfactors-odata/README.md)** | OData V2 | Consumo da sandbox do SAP Business Accelerator Hub, API Key em header, Groovy |
| **[Calculadora SOAP](integracoes-sap/calculadora-soap/README.md)** | SOAP 1.1, WSDL | Conversão REST para SOAP com o adapter SOAP nativo |

## Arquitetura da API de NF-e

```mermaid
flowchart LR
    A[Cliente REST] -- JSON --> P[API Management<br/>API Key + Quota]
    P --> B1[iFlow JSON]
    A -- XML NF-e --> R{Router<br/>Content-Type}
    R -- XML --> V[XML Validator<br/>XSD]
    R -- outro --> E415[HTTP 415]
    V --> X[XSLT<br/>XML para JSON]
    B1 --> G[Groovy<br/>validação e cálculo]
    X --> G
    VM[(Value Mapping<br/>regras por produto)] -.-> G
    G --> D[(Data Store<br/>histórico)]
    D --> S[Resposta JSON]
    A -- ID --> H[iFlow de consulta]
    H --> D
```

São três iFlows: entrada em JSON, entrada em XML da NF-e e consulta do histórico por ID.

## Competências e onde encontrar

| Competência | Onde |
|---|---|
| Groovy: parse de JSON, validação, `BigDecimal`, tratamento de erro | [`src/scripts`](src/scripts) |
| XSLT 2.0 com namespace da NF-e | [`src/mappings`](src/mappings) |
| Validação de XML contra XSD | [`src/schemas`](src/schemas) |
| Value Mapping lido por `ValueMappingApi`, com valor padrão de fallback | [`src/scripts`](src/scripts) |
| Data Store com chave de negócio, criptografia e expiração de 30 dias | [`iflow`](iflow) |
| API Proxy com Quota, Verify API Key e Raise Fault | [`apim`](apim) |
| Testes locais, sem tenant (23 verificações) | [`test`](test) |

## Tratamento de erros

| HTTP | Quando ocorre | Como é tratado |
|---|---|---|
| 400 | Dados inválidos, XML fora do XSD ou ID mal formado | Groovy, XML Validator e Router |
| 401 | API Key ausente ou inválida | Verify API Key |
| 404 | ID não encontrado no histórico | Exception Subprocess |
| 415 | Formato diferente de XML no endpoint de NF-e | Router por `Content-Type` |
| 429 | Limite de chamadas excedido | Quota e Raise Fault |
| 500 | Falha de configuração | Exception Subprocess e Groovy |

## Decisões técnicas

| Decisão | Motivo |
|---|---|
| XSLT em vez de Message Mapping | É texto, versionável e testável fora do tenant |
| Endpoint separado para XML | Evita alterar o iFlow JSON, que já estava implantado e testado |
| Value Mapping em vez de parâmetro | Muda regras sem reimplantar o iFlow |
| Chave de negócio no Data Store | Permite rastrear e consultar cada processamento |
| Router antes do XSLT | Barra o formato errado antes do mapeamento |
| Quota em vez de Spike Arrest | A Quota distribuída conta as chamadas de forma centralizada |

## Estrutura

```
├── src/                 Scripts Groovy, XSLT e XSD
├── iflow/               Pacote exportado do CPI
├── apim/                API Proxy exportado
├── integracoes-sap/     Integrações OData e SOAP
├── test/                Testes locais, mocks e payloads
└── docs/                Passo a passo, evoluções e prints do tenant
```

## Como rodar os testes

Requer Groovy 3 ou superior:

```bash
groovyc -d build $(find test/mock -name "*.groovy")
groovy -cp build test/RodarTestes.groovy
```

## Documentação

- [Passo a passo do iFlow base](docs/passo-a-passo-iflow.md)
- [Evoluções e melhorias](docs/evolucoes.md)
- [Prints do tenant](docs/img)
- [Integração OData com SuccessFactors](integracoes-sap/successfactors-odata/README.md)
- [Integração SOAP via WSDL](integracoes-sap/calculadora-soap/README.md)

## Próximo passo

- [ ] Endpoint assíncrono com JMS

## Autora

**Adriana Vital** | Consultora SAP Integration Suite (CPI) | SAP Certified Integration Developer

[LinkedIn](https://www.linkedin.com/in/adrianavsantos/)
