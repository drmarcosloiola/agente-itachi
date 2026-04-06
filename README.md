# Agente Itachi — Criação Automática de Posts Médicos no Instagram

Agente autônomo que scrapa perfis de experts no Instagram, adapta o conteúdo para a voz do médico usuário, edita um template no Canva e exporta o design + legenda prontos para publicar.

Criado por [@drmarcosloiola](https://github.com/drmarcosloiola)

---

## O que o agente faz

1. Acessa o perfil público de um expert no Instagram
2. Lê e lista os posts estáticos disponíveis
3. Verifica quais temas você já replicou (sem repetir)
4. Seleciona o próximo post da fila
5. Adapta o texto para a sua voz — português brasileiro, tom clínico acessível, dentro das normas do CFM
6. Edita o template no Canva (só o texto, sem mexer no visual)
7. Exporta o PNG e cria o arquivo `.txt` com a legenda pronta para o Instagram

---

## Pré-requisitos

- Claude Code instalado no seu computador
- Canva conectado via MCP no Claude
- Navegador disponível para o agente acessar o Instagram

---

## Configuração antes de usar

Abra o arquivo `prompt.md` e ajuste as duas variáveis abaixo:

### 1. ID do template no Canva

Localize esta linha no prompt:

```
Acesse o template Canva com ID: DAHD4m_sU_g
```

Substitua `DAHD4m_sU_g` pelo ID do **seu** template no Canva.

Para encontrar o ID: abra o design no Canva → olhe a URL → o ID é a sequência de caracteres após `/design/`.

### 2. Pasta de trabalho

Localize esta linha no prompt:

```
Salve na pasta configurada pelo usuário (ver README.md — variável PASTA_DE_TRABALHO)
```

E informe ao agente no primeiro uso qual é a sua pasta. Exemplo:

```
/Users/seunome/Google Drive/Social Media/Posts
```

---

## Como usar

### No Claude Code

1. Clone este repositório:
```bash
git clone https://github.com/drmarcosloiola/agente-itachi
```

2. Abra o Claude Code na pasta:
```bash
cd agente-itachi
```

3. Cole o conteúdo do `prompt.md` como system prompt do agente

4. Para iniciar, envie apenas o handle do expert:
```
@handle_do_expert
```

5. Para continuar com o próximo post do mesmo expert:
```
próximo
```

---

## Estrutura de arquivos gerados

O agente cria automaticamente uma pasta por expert:

```
Posts_[handle]/
  ├── Post_A1.png   ← design exportado do Canva
  ├── Post_A1.txt   ← legenda pronta para o Instagram
  ├── Post_A2.png
  ├── Post_A2.txt
  └── ...
```

---

## Regras embutidas no agente

- Nunca repete um tema já trabalhado
- Nunca altera elementos visuais do template — apenas texto
- Segue as normas éticas do CFM (sem promessas de cura, sem alarmismo)
- Output sempre em português brasileiro, mesmo que o expert original poste em inglês

---

## Problemas comuns

**O agente não consegue acessar o Instagram**
O Instagram bloqueia bots com frequência. Se isso acontecer, o agente vai descrever o erro e sugerir alternativas.

**O template do Canva não foi encontrado**
Confirme que o ID está correto e que o design está na sua conta do Canva conectada ao MCP.

**Todos os posts já foram replicados**
O agente vai informar e sugerir que você indique um novo expert.

---

## Licença

Uso pessoal e educacional. Adaptações são bem-vindas — se melhorar, compartilha.
