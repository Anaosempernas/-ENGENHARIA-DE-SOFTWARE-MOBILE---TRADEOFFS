# Diário de Bordo: app React Native e arquitetura na AWS

**Disciplina:** Desenvolvimento Mobile (Engenharia de Software Mobile, Tradeoffs)
**Grupo:** João Pedro Francisco Furtado e Julia Rafaella de Souza Rodrigues


> **Foco do trabalho:** toda decisão tem um custo. Em cada escolha abaixo aparece o que ganhamos, o que perdemos e quando mudaríamos de ideia.

---

## 1. Visão do produto

### 1.1 Problema e público

Quem viaja, trabalha em campo (obra, agricultura, vistoria) ou só gosta de registrar o dia perde anotações quando o sinal de internet cai. Muitos apps de notas dependem da nuvem e travam justamente nessa hora.

O **Diário de Bordo** salva cada registro (foto, texto e local) primeiro no celular e sincroniza com a nuvem quando a internet volta.

**Público:** pessoas que registram momentos ou ocorrências fora de casa, muitas vezes com sinal ruim.

### 1.2 Funcionalidades

| # | Funcionalidade | Tipo |
|---|---|---|
| 1 | Cadastro e login (e-mail e senha, ou conta Google) | Essencial |
| 2 | Criar registro com foto, texto e localização (GPS) | Essencial |
| 3 | Lista de registros em ordem cronológica e tela de detalhe | Essencial |
| 4 | Funcionar offline e sincronizar sozinho quando a internet voltar | Essencial |
| 5 | Excluir um registro e excluir a própria conta (LGPD) | Essencial |
| 6 | Lembrete diário local ("registre seu dia") | Desejável |
| 7 | Modo escuro | Desejável |
| 8 | Compartilhar um registro (texto e foto) pelo menu do celular | Desejável |

### 1.3 Restrições (ponto de partida das decisões)

| Restrição | Valor |
|---|---|
| Equipe | 2 pessoas, com conhecimento de React Native (aulas de Expo) |
| Prazo | 10 semanas |
| Orçamento | Próximo de zero: créditos de conta nova da AWS e planos gratuitos |
| Usuários | Poucos no começo, crescimento incerto |

### 1.4 Estimativa de uso e premissas

| Item | Valor | Premissa |
|---|---|---|
| Usuários ativos no lançamento | 100 | Turma, amigos e grupo de teste |
| Usuários ativos em 12 meses | 1.000 | Cenário esperado |
| Cenário de estresse | 10.000 | Se o app "viralizar" |
| Registros por usuário por mês | 20 | Uso quase diário |
| Tamanho da mídia | 1 MB por foto | Foto reduzida e comprimida no celular (lado maior de 1600 px, JPEG) |
| Tamanho do texto/metadados | 1 KB por registro | Texto, coordenadas, datas |
| Requisições por usuário por mês | 100 | 40 de escrita (URL de upload + gravação) e 60 de leitura/sincronização |
| Fotos baixadas por usuário por mês | 30 (≈ 30 MB) | Ver registros em outro aparelho ou após reinstalar |

Com 1.000 usuários, são cerca de 100 mil requisições por mês, ou **≈ 3.300 por dia**. Com 100 usuários, ≈ 330 por dia.

---

## 2. Decisões do lado do app (React Native)

### 2.1 Expo ou React Native "puro"

| | |
|---|---|
| **Escolha** | Expo (com *development builds* quando precisar de módulo nativo) |
| **Descartada** | React Native puro (CLI) |
| **Ganhamos** | Velocidade de desenvolvimento, builds na nuvem (EAS), atualizações OTA (só JavaScript), bibliotecas de câmera, GPS e SQLite prontas |
| **Perdemos** | Liberdade total para módulos nativos próprios (exige *development build* e plugins), app um pouco maior, dependência do ecossistema Expo |
| **Mudaríamos se** | Precisássemos de um módulo nativo que nenhum plugin cobre |

### 2.2 React Native ou nativo (Swift e Kotlin)

| | |
|---|---|
| **Escolha** | React Native (um código para iOS e Android) |
| **Descartada** | Apps nativos separados |
| **Ganhamos** | Metade do custo de equipe: 2 pessoas entregam as duas plataformas em 10 semanas |
| **Perdemos** | Desempenho máximo e aparência 100% nativa em casos extremos |
| **Mudaríamos se** | O app virasse algo pesado em gráficos, vídeo ou sensores |

### 2.3 Navegação

**Escolha: Expo Router** (rotas por arquivos, links profundos prontos). **Descartada:** React Navigation puro. **Ganhamos** menos configuração. **Perdemos** um pouco de controle fino sobre a navegação. **Mudaríamos se** precisássemos de fluxos de navegação muito customizados.

### 2.4 Gerenciamento de estado

- **Estado local** é o que só importa para a tela: texto digitado, aba aberta, modal visível.
- **Estado do servidor** é o que vive na nuvem e o app apenas "espelha": lista de registros, perfil. Ele pode ficar velho, falhar e precisa de cache e nova tentativa.

| | |
|---|---|
| **Escolha** | **TanStack Query** (estado do servidor: cache, *refetch*, tentativas) + **Zustand** (estado local pequeno) |
| **Descartada** | Redux Toolkit; Context para tudo |
| **Ganhamos** | Pouco código; cada ferramenta resolve um problema |
| **Perdemos** | Duas bibliotecas para aprender |
| **Mudaríamos se** | O estado local ficasse grande e cheio de regras (aí Redux Toolkit compensa) |

### 2.5 Armazenamento local, offline e conflitos

| | |
|---|---|
| **Escolha** | **expo-sqlite** para os registros, **expo-file-system** para as fotos e **expo-secure-store** para os tokens de login |
| **Descartadas** | AsyncStorage (sem consultas, lento com muitos dados), MMKV (só chave-valor), WatermelonDB (poderoso, mas mais complexo de montar) |
| **Ganhamos** | Consultas por data, tabela com status de sincronização, dados seguros no aparelho |
| **Perdemos** | Mais código que AsyncStorage; precisamos cuidar das migrações do banco local |
| **Mudaríamos se** | O volume de dados exigisse sincronização automática avançada (WatermelonDB) |

**O que fica no aparelho:** todos os registros do usuário, as fotos e a fila de sincronização.

**O app funciona offline?** Sim. Criar, ver e excluir registros funciona sem internet. Login novo e sincronização precisam de rede.

**Como sincronizamos e resolvemos conflitos:**

1. Cada registro nasce com **ID único (UUID) gerado no app** e status `pendente`.
2. Ao detectar internet, o app envia a foto ao S3 e depois os dados à API. Se cair no meio, repete: a gravação é **idempotente** (mesmo ID gera o mesmo registro, sem duplicar).
3. Conflito: cada registro pertence a um único usuário e é raramente editado em dois aparelhos ao mesmo tempo. Regra: **vale a última alteração** (`updatedAt`). Exclusões viram uma marca (`deletedAt`) para o outro aparelho também apagar.

### 2.6 Recursos nativos

| Recurso | Módulo | Permissão | Se o usuário negar |
|---|---|---|---|
| Câmera | `expo-image-picker` (abre a câmera) | Câmera | Pode escolher foto da galeria ou salvar o registro só com texto |
| Localização (GPS) | `expo-location` | Localização "ao usar o app" (sem background) | Registro sai sem local; o usuário pode digitar o lugar |
| Notificações | `expo-notifications` (apenas lembrete **local**) | Notificações | Sem lembrete; o resto do app funciona igual |
| Sensores | Não usamos | | |
| Biometria | Não usamos no MVP (ideia: travar o diário com digital, na fase 2) | | |

Regra geral: **nenhuma permissão bloqueia o app**. Pedimos a permissão só na hora em que o recurso é usado, com uma frase explicando o motivo.

### 2.7 Interface

| | |
|---|---|
| **Escolha** | `StyleSheet` do próprio React Native, componentes simples nossos, modo escuro com `useColorScheme` |
| **Descartadas** | NativeWind, Tamagui, biblioteca pronta de componentes |
| **Ganhamos** | Zero dependência extra, fácil de explicar e de depurar |
| **Perdemos** | Mais trabalho manual para botões e campos |
| **Mudaríamos se** | A equipe crescesse e precisasse de um *design system* compartilhado |

**Acessibilidade:** `accessibilityLabel` nos botões e imagens, alvos de toque com pelo menos 44 px, contraste suficiente e suporte ao tamanho de fonte do sistema.

### 2.8 Publicação (App Store e Google Play)

| | Apple App Store | Google Play |
|---|---|---|
| Conta | Apple Developer Program: **US$ 99 por ano** | Conta de desenvolvedor: **US$ 25, uma vez** |
| Revisão | Revisão manual a cada versão; costuma levar de 1 a 2 dias, mas varia | Revisão automática e manual; costuma ser mais rápida, mas contas pessoais novas podem exigir um período de teste fechado antes da produção (confirmar na Play Console) |
| Build | Gerado na nuvem pelo EAS (não precisa de Mac) | Gerado na nuvem pelo EAS |

**Tipos de build (perfis do EAS):**

- **Development:** com ferramentas de desenvolvimento, para programar e depurar em aparelho real.
- **Preview:** parecido com o final, distribuído para testadores (APK no Android; no iOS exige conta Apple paga).
- **Production:** assinado e enviado às lojas com o EAS Submit.

---

## 3. Arquitetura na AWS

### 3.1 Diagrama geral

```mermaid
flowchart LR
  subgraph CEL["Celular (React Native + Expo)"]
    APP["App Diário de Bordo"]
    SQL[("SQLite local<br/>fila offline")]
    SEC["SecureStore<br/>tokens de login"]
  end

  subgraph FORA["Fora da AWS"]
    GOO["Google<br/>login social"]
    EAS["Expo EAS<br/>build, submit, OTA"]
    LOJ["App Store e<br/>Google Play"]
  end

  subgraph AWS["AWS - região São Paulo"]
    COG["Cognito<br/>User Pool"]
    API["API Gateway<br/>HTTP API"]
    LAM["Lambda<br/>Node.js"]
    DDB[("DynamoDB<br/>registros")]
    S3[("S3<br/>fotos privadas")]
    CW["CloudWatch<br/>logs e alarmes"]
  end

  APP --- SQL
  APP --- SEC
  APP -->|"1. login"| COG
  COG <-->|"login social"| GOO
  APP -->|"2. chamadas com token JWT"| API
  API -->|"valida o token"| COG
  API --> LAM
  LAM --> DDB
  LAM -->|"3. URL pré-assinada"| APP
  APP -->|"4. envia a foto direto"| S3
  LAM --> CW
  EAS -->|"builds"| LOJ
  LOJ -->|"instalação"| APP
  EAS -->|"atualização OTA (JS)"| APP
```

### 3.2 Fluxo de dados: salvar um registro

```mermaid
sequenceDiagram
  actor U as Usuário
  participant A as App (SQLite)
  participant G as API Gateway + Lambda
  participant S as S3
  participant D as DynamoDB

  U->>A: cria registro (foto, texto, GPS)
  A->>A: salva no SQLite (status pendente, ID único)
  Note over A: Sem internet? Fica na fila
  A->>G: POST /upload-url (token JWT)
  G-->>A: URL pré-assinada (validade de 5 min)
  A->>S: PUT da foto direto no S3
  A->>G: PUT /registros/{id} (texto, GPS, chave da foto)
  G->>D: grava (idempotente pelo ID)
  G-->>A: 200 OK
  A->>A: marca como sincronizado
```

**Quem consegue ler o quê:** o token do Cognito (JWT) identifica o usuário (`sub`). A Lambda só lê e grava itens e fotos cujo caminho começa com esse `sub` (`users/{sub}/...`). O bucket S3 é privado: sem URL pré-assinada, ninguém acessa uma foto.

### 3.3 Serviços escolhidos e por quê

| Necessidade | Serviço | Por quê (e o tradeoff) |
|---|---|---|
| Login e cadastro | **Cognito User Pool** (e-mail/senha e login Google) | Delegamos o que é arriscado de construir (guardar senha, recuperar conta, tokens). Risco do caminho próprio: erro de segurança e vazamento de senhas. Perdemos controle total do fluxo de login |
| Credenciais temporárias | **Não usamos Identity Pool** | O app **nunca** acessa serviços da AWS direto: tudo passa pela API (ou por URL pré-assinada). Menos permissões soltas para vigiar |
| API | **API Gateway HTTP API** (estilo REST) | Mais barata que a REST API e já valida token JWT do Cognito. REST é mais simples para o time e para o app que GraphQL (AppSync). Perdemos recursos avançados (chaves de uso, alguns filtros) |
| Lógica de negócio | **Lambda** | Poucas requisições = custo perto de zero e nada para administrar. Perdemos: partida a frio (primeira chamada mais lenta) e limites de execução. Fargate só compensa com tráfego alto e constante |
| Banco de dados | **DynamoDB** (modo sob demanda) | O acesso é simples: "todos os registros de um usuário, por data" (chave de partição = usuário, chave de ordenação = data + ID). Não há JOINs nem relações entre tabelas. Perdemos consultas livres e relatórios; se o app crescer com recursos sociais (comentários, compartilhamento), o modelo **relacional** (Aurora PostgreSQL) passa a valer a pena |
| Arquivos e mídia | **S3 + URLs pré-assinadas** | O app envia a foto direto ao S3: a Lambda não gasta tempo nem paga banda. Perdemos: um passo a mais no app e menos controle antes de gravar (limitamos tipo e tamanho na URL) |
| Observabilidade | **CloudWatch** (logs e alarmes) | Alarme de erros na Lambda e de falhas 5xx na API avisa por e-mail antes do usuário reclamar |
| Segredos | **SSM Parameter Store** | Chaves (ex.: segredo do login Google) ficam na AWS, nunca no app. Mais simples e barato que Secrets Manager para este tamanho |
| Deploy e infraestrutura | **AWS SAM** + GitHub Actions | Todo o ambiente é recriado a partir de um arquivo (`template.yaml`). Mais simples que CDK para 2 pessoas |

### 3.4 Serviços avaliados e não usados

| Necessidade | Decisão | Motivo |
|---|---|---|
| Notificações push remotas | **Não usamos** (só lembrete local) | O MVP não precisa. Conferimos a documentação: o suporte ao **Amazon Pinpoint terminou em 30/10/2026**, e o envio de push passou para o **AWS End User Messaging** (o SNS também tem push para celular). Se um dia precisarmos, avaliamos os dois |
| E-mail e SMS | Cognito (e-mail padrão) | Para confirmar cadastro basta o e-mail. SES se o volume crescer; SMS custa por mensagem, então fica fora |
| Backend pronto (Amplify) | **Descartado** | Acelera o começo, mas perdemos controle e sair dele dá trabalho. Trocamos velocidade inicial por clareza da arquitetura |
| Busca | Não usamos | Lista por data e filtro no próprio app bastam. OpenSearch seria um custo fixo alto para pouco ganho |
| Localização e mapas | Não usamos AWS | Só guardamos latitude e longitude; para mostrar o endereço usamos o geocodificador do celular (`expo-location`) e abrimos o app de mapas |
| Imagens e IA | Não usamos | Reconhecimento de imagem seria "enfeite que aumenta custo" |
| Filas e eventos | Não usamos | A sincronização é uma chamada simples; nada precisa ser assíncrono no servidor |

### 3.5 Como a arquitetura evita segredos no app

Qualquer chave colocada no código do app pode ser extraída. Por isso:

- O app contém **somente informações públicas**: URL da API, ID do User Pool e ID do cliente do Cognito. Não são segredos.
- **Nenhuma chave da AWS** está no app: ele usa o token do usuário e URLs pré-assinadas de 5 minutos.
- O segredo do login Google fica no Cognito e no Parameter Store, nunca no código do app.
- Tokens de login ficam no **SecureStore** (Keychain no iOS e Keystore no Android).
- O bucket S3 tem *Block Public Access* ligado, e a Lambda tem permissões mínimas (só a tabela e o prefixo do bucket).

**Partes que não são AWS (no diagrama):** App Store e Google Play (distribuição), Expo EAS (build, envio às lojas e atualizações OTA) e Google (provedor de login social).

---

## 4. Tabela de tradeoffs

| Decisão | Escolha | Alternativa descartada | O que ganhamos | O que perdemos | Quando mudaríamos |
|---|---|---|---|---|---|
| Plataforma do app | Expo (React Native) | React Native puro | Velocidade, builds na nuvem, OTA | Módulos nativos próprios ficam mais difíceis | Se precisarmos de um módulo nativo sem plugin |
| Tecnologia mobile | React Native | Swift e Kotlin separados | Um código, 2 pessoas, 2 plataformas | Desempenho máximo e visual 100% nativo | Se o app virar pesado em gráficos ou vídeo |
| Navegação | Expo Router | React Navigation | Menos configuração, links prontos | Controle fino de fluxos | Se os fluxos ficarem muito customizados |
| Estado | TanStack Query + Zustand | Redux Toolkit | Pouco código, cache pronto | Duas bibliotecas para aprender | Se o estado local crescer muito |
| Dados no aparelho | expo-sqlite | AsyncStorage | Consultas por data, fila de sincronização | Mais código e migrações | Se precisarmos de sincronização avançada (WatermelonDB) |
| Login | Cognito | Autenticação própria | Segurança pronta, 10 mil usuários ativos grátis | Pouco controle do fluxo de login | Se passarmos de 10 mil ativos e o custo pesar |
| API | API Gateway HTTP API | AppSync (GraphQL) e REST API | Barata, token JWT embutido, simples | Recursos avançados da REST API | Se precisarmos de GraphQL ou de chaves de uso |
| Lógica de negócio | Lambda | ECS/Fargate | Custo ~0 com pouco tráfego, nada a administrar | Partida a frio e limites de execução | Se o tráfego for alto e constante |
| Banco | DynamoDB | Aurora (SQL) | Escala simples e custo baixo com pouco uso | JOINs e consultas livres | Se surgirem relatórios ou recursos sociais complexos |
| Fotos | S3 + URL pré-assinada | Enviar pela API (backend) | Upload direto; a Lambda não paga banda | Um passo a mais no app | Se precisarmos processar a foto antes de gravar |
| Infraestrutura | SAM + GitHub Actions | Amplify | Controle e saída fácil | Começo mais lento | Se faltar tempo para cuidar da infraestrutura |

**Critério de desempate usado quando duas opções empatavam:** escolher a que 2 pessoas conseguem entender, explicar e operar em 10 semanas.

---

## 5. Estimativa de custo

### 5.1 Como calculamos

Estimativa própria com **preços de lista** (região us-east-1) e as premissas da seção 1.4, no pior mês do primeiro ano (fotos acumuladas: 20 registros × 12 meses × 1 MB = 240 MB por usuário). A região de São Paulo costuma ser **mais cara**: antes de apresentar, refazer no **AWS Pricing Calculator** (calculator.aws) com a região escolhida e anexar a captura de tela.

Preços usados (conferir no Calculator): API Gateway HTTP US$ 1,00 por milhão de requisições; Lambda US$ 0,20 por milhão de requisições (mais tempo de execução, desprezível aqui); DynamoDB sob demanda US$ 0,625 por milhão de gravações, US$ 0,125 por milhão de leituras e 25 GB de armazenamento grátis; S3 US$ 0,023 por GB-mês, US$ 0,005 por mil PUT, US$ 0,0004 por mil GET e transferência de saída de US$ 0,09 por GB depois dos primeiros 100 GB do mês; Cognito com 10.000 usuários ativos por mês grátis.

### 5.2 Resultado

| Serviço (US$ por mês) | 100 usuários | 1.000 usuários | 10.000 usuários |
|---|---|---|---|
| API Gateway (10 mil / 100 mil / 1 milhão de requisições) | 0,01 | 0,10 | 1,00 |
| Lambda | 0,00 | 0,04 | 0,40 |
| DynamoDB (gravações, leituras; armazenamento dentro dos 25 GB grátis) | 0,00 | 0,02 | 0,20 |
| Cognito (até 10.000 ativos grátis) | 0,00 | 0,00 | 0,00 |
| S3: armazenamento (24 GB / 240 GB / 2.400 GB) | 0,55 | 5,52 | 55,20 |
| S3: requisições (PUT e GET) | 0,01 | 0,11 | 1,12 |
| Transferência de saída (3 GB / 30 GB / 300 GB) | 0,00 | 0,00 | 18,00 |
| CloudWatch (logs e alarmes, estimativa) | 0,00 | 0,00 | 2,00 |
| **Total aproximado** | **≈ US$ 0,60** | **≈ US$ 6** | **≈ US$ 78** |
| **Serviço que mais pesa** | S3 (armazenamento) | S3 (armazenamento) | S3 (armazenamento e transferência: ≈ 94% do total) |

**Leitura do resultado:** o custo é dominado pelas **fotos**, não pelo código. Por isso o app comprime a foto antes de enviar. Ponto de atenção: acima de 10.000 usuários ativos o Cognito deixa de ser grátis (US$ 0,015 por usuário ativo no plano Essentials; 20.000 ativos ≈ US$ 150 por mês).

### 5.3 Camada gratuita e créditos da AWS

As regras mudaram: contas criadas depois de 15/07/2025 não têm mais os 12 meses de camada gratuita fixa. Hoje, uma conta nova recebe **US$ 100 em créditos** ao se cadastrar e pode ganhar **até mais US$ 100** completando atividades. O *plano gratuito* dura até **6 meses** ou até acabarem os créditos, o que vier primeiro. Depois é preciso migrar para o plano pago. Também há serviços com oferta "sempre gratuita" (como os 10.000 usuários do Cognito e os 25 GB do DynamoDB). Os termos avisam que contas do plano gratuito não devem processar dados sensíveis: para um lançamento real, usar plano pago.

Fontes: AWS Free Tier FAQs (aws.amazon.com/free/faqs/) e AWS Free Tier Terms (aws.amazon.com/free/terms).

Conclusão: **o lançamento (100 usuários) fica dentro dos créditos**.

### 5.4 Custos fora da AWS

| Item | Custo | Observação |
|---|---|---|
| Apple Developer Program | US$ 99 por ano | Necessário para App Store e para testar em iPhone fora do Expo Go |
| Google Play (conta de desenvolvedor) | US$ 25, uma vez | |
| Domínio (.com.br) | ≈ R$ 40 por ano | Valor aproximado, confirmar no Registro.br |
| E-mail de suporte | Grátis | Conta Gmail do projeto |
| Expo EAS | Plano Free: US$ 0 (builds limitados, fila lenta). Plano Starter: US$ 19 por mês, com US$ 45 de crédito de build | Fonte: docs.expo.dev/billing |
| Ferramentas (GitHub, VS Code, Figma, Mermaid) | Grátis | |

Para a **nota da disciplina**, as contas de loja não são obrigatórias: usamos Expo Go, emuladores e builds *preview* para Android.

---

## 6. Riscos e plano B

**O que acontece se a internet cair?** O app é *offline-first*: o registro é salvo no SQLite e entra na fila. Quando a rede volta, a sincronização envia tudo sozinha, com nova tentativa progressiva (espera maior a cada falha).

**O que acontece se um serviço da AWS ficar indisponível?** Os dados continuam seguros no celular e a fila tenta de novo mais tarde. Aceitamos o risco de ficar em **uma só região**: para um diário, a complexidade de várias regiões não compensa. O alarme do CloudWatch nos avisa.

**Como protegemos dados pessoais? (LGPD, Lei 13.709/2018)**

- **Dados coletados:** e-mail, nome (opcional), textos, fotos e localização dos registros. Tudo isso é dado pessoal, e fotos podem mostrar outras pessoas.
- **Base legal:** consentimento, pedido na criação da conta e antes de usar a localização, com política de privacidade em linguagem simples.
- **Onde ficam:** AWS, região **São Paulo (sa-east-1)**; bucket privado e criptografado.
- **Exclusão:** botão **"Excluir minha conta"** dentro do app, que apaga o usuário no Cognito, os itens no DynamoDB e as fotos no S3. Deixamos o backup contínuo (PITR) do DynamoDB desligado no MVP para que a exclusão seja de fato imediata. Esse botão também é exigido pela Apple para apps com criação de conta.

**Maior risco técnico e como reduzimos:** a **sincronização offline** (registro duplicado ou perdido). Reduzimos com ID único gerado no app, gravação idempotente, envio da foto antes dos dados e testes em modo avião.

**Como migraríamos se o custo explodisse?**

1. Fotos menores e **miniaturas** para a lista.
2. Regra de ciclo de vida do S3: fotos antigas vão para classes mais baratas (S3 Standard-IA ou Glacier).
3. Se a transferência pesar, CloudFront na frente do S3 ou trocar o armazenamento por outro provedor, já que o app só conhece URLs.
4. Se o Cognito passar do plano grátis, migrar o pool para o plano Lite (mais barato por usuário ativo, com menos recursos) ou revisar o provedor de login.

---

## 7. Roteiro de desenvolvimento

### 7.1 O que entra no MVP e o que fica para depois

| Entra no MVP | Por quê |
|---|---|
| Login e cadastro (Cognito) | Sem usuário não há dados |
| Criar registro com foto, texto e GPS | É a razão de existir do app |
| Lista, detalhe e exclusão de registro | Fecha o ciclo de uso |
| Offline e sincronização | Diferencial do produto e maior risco: começa cedo |
| Excluir conta | LGPD e regra da Apple |

| Fica para depois | Por quê |
|---|---|
| Lembrete diário, modo escuro, compartilhar | Desejáveis, baixo risco |
| Push remoto, busca, mapa interativo, biometria, IA | Custo e complexidade sem ganho para o MVP |

### 7.2 Linha do tempo (10 semanas)

| Semana | Entrega |
|---|---|
| 1 | Restrições, telas no papel, repositório, conta AWS e projeto Expo |
| 2 | Cognito e telas de login e cadastro |
| 3 | Telas principais e banco local (SQLite) |
| 4 | Câmera, GPS e tratamento de permissões negadas |
| 5 | API, Lambda e DynamoDB (criar e listar registros) |
| 6 | Upload de fotos com URL pré-assinada |
| 7 | Fila de sincronização offline |
| 8 | Exclusão de conta, modo escuro e acessibilidade |
| 9 | Testes (aparelhos reais e grupo pequeno) e correções |
| 10 | Builds *preview* e *production*, documentação e ensaio da apresentação |

### 7.3 Como testaríamos

- **Snack ou Expo Go:** protótipo das telas e dos recursos do aparelho logo no começo.
- **Emuladores** (Android Studio e simulador do iOS): fluxos e tamanhos de tela.
- **Aparelhos reais:** câmera, GPS, permissões negadas e modo avião (principal teste da sincronização).
- **Grupo pequeno** (5 a 10 pessoas): build *preview* por 1 semana, com um formulário curto de feedback.

---

## 8. Referências

- AWS Free Tier FAQs: https://aws.amazon.com/free/faqs/
- AWS, "Free Tier now offers $200 in credits" (16/07/2025): https://aws.amazon.com/about-aws/whats-new/2025/07/aws-free-tier-credits-month-free-plan
- AWS Free Tier Terms: https://aws.amazon.com/free/terms
- Amazon Pinpoint, fim do suporte: https://docs.aws.amazon.com/pinpoint/latest/userguide/migrate.html
- Amazon Cognito, preços: https://aws.amazon.com/cognito/pricing/
- Amazon DynamoDB, preços sob demanda: https://aws.amazon.com/dynamodb/pricing/on-demand
- Amazon S3, API Gateway e Lambda, páginas de preços: aws.amazon.com/s3/pricing, aws.amazon.com/api-gateway/pricing, aws.amazon.com/lambda/pricing
- AWS Pricing Calculator: https://calculator.aws
- Expo, planos e cobrança: https://docs.expo.dev/billing/plans
- Expo: https://docs.expo.dev e React Native: https://reactnative.dev
- Apple Developer Program: https://developer.apple.com/programs/whats-included/
- Google Play Console, taxa de registro: https://support.google.com/googleplay/android-developer/answer/113468
- AWS Well-Architected Framework (pilares: segurança, confiabilidade, custo, desempenho, excelência operacional e sustentabilidade)
- Lei Geral de Proteção de Dados (Lei 13.709/2018)

> **A confirmar antes de entregar:** preços finais no AWS Pricing Calculator (região de São Paulo), número atual de builds do plano Free do EAS, regras de teste fechado da Google Play para contas novas e valor do domínio no Registro.br.
