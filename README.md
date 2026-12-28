
# CCP_ACBrNano

![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-orange)
![Platform](https://img.shields.io/badge/Platform-Windows-blue)
![.NET](https://img.shields.io/badge/.NET-10-512BD4)
![Architecture](https://img.shields.io/badge/Architecture-x86-lightgrey)
![Language](https://img.shields.io/badge/Language-C%23-239120)
![Access](https://img.shields.io/badge/Access-Private-red)

## Sobre o projeto

O **CCP_ACBrNano** é uma ferramenta de uso interno da
**CCP Informática**, destinada à centralização das
operações de configuração, emissão, monitoramento
e diagnóstico fiscal dos sistemas da empresa.

O projeto tem como objetivo consolidar, em uma única
aplicação, as funcionalidades atualmente distribuídas
entre:

- ACBrMonitorPLUS;
- ACBF_NF;
- Ferramentas de configuração fiscal;
- Ferramentas de DEBUG e edição de XML;
- Utilitários de consulta e diagnóstico fiscal.

A aplicação utilizará a ACBrLib como motor fiscal,
mantendo uma interface própria e buscando preservar
a compatibilidade com os sistemas legados da CCP.

## Objetivos

- Centralizar as configurações fiscais.
- Simplificar os procedimentos de suporte técnico.
- Reduzir a dependência de aplicações intermediárias.
- Preservar a compatibilidade com os sistemas COBOL.
- Melhorar a rastreabilidade das operações fiscais.
- Facilitar a identificação de falhas de emissão.
- Proporcionar maior autonomia tecnológica à CCP.

## Funcionalidades previstas

### Configuração fiscal

- Gerenciamento de certificados digitais A1.
- Configuração de ambientes fiscais.
- Gerenciamento de diretórios e arquivos INI.
- Configuração de WebServices.
- Configuração de impressoras e geração de PDF.

### Emissão de documentos fiscais

- NF-e — Modelo 55.
- NFC-e — Modelo 65.
- NFS-e.
- DANFE completo e simplificado.
- Consulta e eventos fiscais.
- Integração com os sistemas AFM-3000 e SGL-3000.

### DEBUG XML

- Interceptação de documentos antes da autorização.
- Visualização e edição controlada de XML.
- Preservação do documento original.
- Comparação das alterações realizadas.
- Validação estrutural do XML.
- Autenticação de usuários autorizados.
- Registro e auditoria das intervenções técnicas.

### Monitoramento SEFAZ

- Monitoramento assíncrono dos serviços fiscais.
- Identificação de indisponibilidades.
- Acompanhamento da disponibilidade dos autorizadores.
- Notificações de instabilidades.
- Processamento independente do fluxo de emissão.

### Consultas e utilitários

- Consulta de NCM.
- Consulta de GTIN.
- Validação de CPF e CNPJ.
- Consulta cadastral de contribuintes.
- Logs operacionais e diagnóstico técnico.

## Tecnologias

| Componente | Tecnologia |
|---|---|
| Linguagem | C# |
| Framework | .NET 10 LTS |
| Interface | WPF / XAML |
| Motor fiscal | ACBrLib |
| Arquitetura inicial | x86 |
| Banco local | SQLite |
| Configurações | INI |
| Segurança | Windows DPAPI |
| Testes automatizados | xUnit |
| Versionamento | Git / GitHub |
| Desenvolvimento assistido | OpenAI Codex |

## Arquitetura conceitual

```mermaid
flowchart TD
    A[Sistemas CCP - COBOL] <--> B[CCP_ACBrNano]

    B --> C[Configuracao Fiscal]
    B --> D[Motor de Emissao]
    B --> E[DEBUG XML]
    B --> F[Monitor SEFAZ]
    B --> G[Consultas Fiscais]
    B --> H[Logs e Auditoria]

    D <--> I[ACBrLib]
    I <--> J[SEFAZ]
    I <--> K[Autorizadores NFS-e]
    I --> L[Impressao e PDF]
```

## Segurança

O projeto deverá respeitar os seguintes princípios:

- Proteção das credenciais fiscais.
- Controle de acesso às funcionalidades restritas.
- Preservação dos documentos fiscais originais.
- Rastreabilidade das intervenções técnicas.
- Prevenção de duplicidade de emissão.
- Isolamento das operações por empresa e terminal.
- Proteção dos dados pessoais e fiscais.
- Observância dos requisitos aplicáveis da LGPD.

Certificados digitais, senhas, tokens, CSC,
XMLs reais de clientes e demais informações
sensíveis não deverão ser versionados.

## Metodologia de desenvolvimento

O projeto adota uma metodologia de desenvolvimento
integral assistido por inteligência artificial,
com autonomia técnica, testes automatizados,
documentação contínua e homologação posterior.

As implementações deverão respeitar as regras
estabelecidas no arquivo AGENTS.md e nos documentos
de especificação técnica do projeto.

## Estado atual

**Checkpoint:** CKP-000

**Status:** Em desenvolvimento.

- [x] Concepção do produto.
- [x] Levantamento das interfaces existentes.
- [x] Definição do escopo funcional.
- [x] Recebimento do material legado.
- [x] Inventário técnico inicial.
- [x] Especificação técnica inicial.
- [ ] Implementação integral.
- [ ] Testes automatizados.
- [ ] Compilação e empacotamento.
- [ ] Homologação operacional.
- [ ] Liberação para produção.

## Projetos relacionados

- ccpEditorNF
- CCP_Monitor_SEFAZ
- AFM-3000
- SGL-3000

## Responsabilidade técnica

**Responsável:** Leandro Vilela

**Equipe:** Triagem e Desenvolvimento

**Empresa:** CCP Informática

## Licenciamento e distribuição

Projeto de uso interno da CCP Informática.

A distribuição da aplicação e de suas dependências
está condicionada às autorizações internas e aos
respectivos termos de licenciamento.

Não é autorizada a distribuição externa sem
aprovação prévia da empresa.

---

**CCP Informática | Triagem e Desenvolvimento**
