# Laboratório de Ransomware com Python – Passo a Passo

## 1. Visão geral

Este laboratório foi desenvolvido com o objetivo de compreender, na prática, o funcionamento de um ransomware, utilizando Python e a biblioteca `cryptography` para realizar operações de criptografia e descriptografia de arquivos.

O projeto foi executado em ambiente controlado, utilizando arquivos de teste para demonstrar o processo de criptografia e posterior recuperação dos dados.

## 2. Estrutura do projeto

A organização inicial dos diretórios e arquivos foi realizada da seguinte forma:

```text
Files/
│
├── test_files/
│   ├── dados_confidenciais
│   └── senhas.txt
│
├── ransomware.py
└── descriptografar.py
```

**Descrição dos componentes:**

- `test_files/`: diretório contendo os arquivos utilizados no laboratório.
- `ransomware.py`: responsável pela geração da chave criptográfica e criptografia dos arquivos.
- `descriptografar.py`: responsável pela recuperação dos arquivos utilizando a chave correspondente.

## 3. Desenvolvimento do ransomware.py

O primeiro script foi desenvolvido para executar as seguintes operações:

1. Gerar uma chave criptográfica utilizando Fernet.
2. Salvar a chave no arquivo `chave.key`.
3. Percorrer os arquivos existentes no diretório `test_files`.
4. Realizar a criptografia dos arquivos encontrados.
5. Criar uma mensagem demonstrativa de resgate.

A implementação utiliza a biblioteca `cryptography.fernet`, que disponibiliza mecanismos de criptografia simétrica.

## 4. Desenvolvimento do descriptografar.py

O segundo script foi desenvolvido para realizar o processo inverso:

1. Carregar a chave armazenada em `chave.key`.
2. Localizar os arquivos existentes no diretório `test_files`.
3. Descriptografar os conteúdos utilizando Fernet.
4. Gravar novamente os dados recuperados nos arquivos originais.

Dessa maneira, os arquivos são recuperados sem a necessidade de criar cópias adicionais.

## 5. Execução do laboratório

Com os scripts e arquivos de teste organizados, a execução foi realizada pelo terminal Linux.

Primeiro, foi executado o script de criptografia:

```bash
python3 ransomware.py
```

Resultado apresentado:

```text
Ransomware executado! Arquivos criptografados!
```

Em seguida, foi realizada a verificação dos arquivos para observar o conteúdo após a criptografia.

```bash
cat test_files/dados_confidenciais
cat test_files/senhas.txt
```

Os conteúdos originais foram substituídos pelos dados criptografados.

## 6. Processo de recuperação

Após verificar a criptografia, foi executado o segundo script:

```bash
python3 descriptografar.py
```

Resultado apresentado:

```text
Arquivos restaurados com sucesso
```

Para validar a recuperação, os arquivos foram consultados novamente:

```bash
cat test_files/dados_confidenciais
cat test_files/senhas.txt
```

Os conteúdos originais foram recuperados corretamente, demonstrando o funcionamento dos dois scripts.

## 7. Resultado final

O laboratório permitiu demonstrar, na prática, as etapas de criptografia e recuperação de arquivos utilizando Python.

Durante o desenvolvimento, foram trabalhados os seguintes conceitos:

- Criptografia simétrica;
- Biblioteca Cryptography e algoritmo Fernet;
- Geração e gerenciamento de chaves;
- Manipulação de arquivos e diretórios;
- Percorrimento de diretórios utilizando `os.walk()`;
- Execução de scripts Python pelo terminal Linux.

## 8. Considerações finais

A atividade contribuiu para ampliar meus conhecimentos sobre criptografia e funcionamento de ameaças como ransomware, permitindo compreender a importância do gerenciamento de chaves e da proteção dos dados.

**Ambiente:** Linux Mint  
**Linguagem:** Python 3  
**Biblioteca:** Cryptography  
**Finalidade:** Estudo e prática em cibersegurança.

---

**Aviso:** Projeto exclusivamente educacional, desenvolvido e testado em ambiente controlado, utilizando arquivos de teste. Não deve ser executado em sistemas ou arquivos de terceiros.
