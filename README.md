# Projeto Xadrez em C#

## 📋 Descrição do Projeto

Este é um projeto de implementação completa de um jogo de xadrez em C#, desenvolvido como uma aplicação de console. O projeto demonstra conceitos avançados de programação orientada a objetos, incluindo herança, polimorfismo, encapsulamento e abstração.

## 🎯 Funcionalidades Implementadas

### ✅ Funcionalidades Básicas
- **Tabuleiro 8x8**: Implementação completa do tabuleiro de xadrez
- **Todas as peças**: Rei, Dama, Torre, Bispo, Cavalo e Peão
- **Movimentos válidos**: Cada peça possui suas regras de movimento específicas
- **Captura de peças**: Sistema completo de captura
- **Alternância de jogadores**: Brancas e pretas alternam jogadas
- **Controle de turnos**: Sistema de turnos com numeração

### ✅ Funcionalidades Avançadas
- **Xeque**: Detecção automática quando o rei está em xeque
- **Xeque-mate**: Detecção de fim de jogo por xeque-mate
- **Jogadas especiais**:
  - **Roque pequeno e grande**: Movimento especial do rei e torre
  - **En passant**: Captura especial do peão
  - **Promoção**: Peão vira dama ao chegar na última linha
- **Validação de movimentos**: Impede movimentos inválidos
- **Interface visual**: Tabuleiro colorido no console
- **Peças capturadas**: Lista das peças capturadas por cor

## 🏗️ Arquitetura do Projeto

### Estrutura de Pastas
```
ProjetoXadrez/
├── tabuleiro/           # Classes base do tabuleiro
│   ├── Cor.cs          # Enum para cores das peças
│   ├── Peca.cs         # Classe abstrata base para todas as peças
│   ├── Posicao.cs      # Representação de posições no tabuleiro
│   ├── Tabuleiro.cs    # Classe principal do tabuleiro
│   └── TabuleiroException.cs # Exceções customizadas
├── xadrez/             # Classes específicas do xadrez
│   ├── PartidaXadrez.cs # Lógica principal da partida
│   ├── PosicaoXadrez.cs # Conversão de coordenadas
│   ├── Rei.cs          # Implementação do rei
│   ├── Dama.cs         # Implementação da dama
│   ├── Torre.cs        # Implementação da torre
│   ├── Bispo.cs        # Implementação do bispo
│   ├── Cavalo.cs       # Implementação do cavalo
│   └── Peao.cs         # Implementação do peão
├── Tela.cs             # Interface do usuário
└── Program.cs          # Ponto de entrada da aplicação
```

### Padrões de Design Utilizados

1. **Herança**: Todas as peças herdam da classe abstrata `Peca`
2. **Polimorfismo**: Cada peça implementa seu próprio `movimentoPossiveis()`
3. **Encapsulamento**: Propriedades privadas e métodos públicos bem definidos
4. **Abstração**: Classe `Peca` abstrata define o contrato para todas as peças

## 🎮 Como Jogar

### Executando o Jogo
```bash
dotnet run
```

### Controles
1. **Origem**: Digite a posição da peça que deseja mover (ex: `e2`)
2. **Destino**: Digite a posição de destino (ex: `e4`)
3. **Formato**: Use coordenadas de xadrez (letra + número)

### Exemplo de Jogada
```
Origem: e2
Destino: e4
```

## 🔧 Tecnologias Utilizadas

- **C# (.NET 9.0)**: Linguagem de programação principal
- **Console Application**: Interface de linha de comando
- **Programação Orientada a Objetos**: Paradigma principal
- **Git**: Controle de versão

## 📚 Conceitos Demonstrados

### Programação Orientada a Objetos
- **Herança**: `Rei`, `Dama`, `Torre`, etc. herdam de `Peca`
- **Polimorfismo**: Cada peça tem comportamento único
- **Encapsulamento**: Dados privados e métodos públicos
- **Abstração**: Interface comum para todas as peças

### Estruturas de Dados
- **Matrizes bidimensionais**: Representação do tabuleiro
- **HashSet**: Armazenamento de peças capturadas
- **Arrays**: Movimentos possíveis de cada peça

### Algoritmos
- **Validação de movimentos**: Verificação de regras específicas
- **Detecção de xeque**: Algoritmo para verificar ameaças ao rei
- **Jogadas especiais**: Implementação de regras complexas

## 🎯 Resultado Final

O projeto resulta em um jogo de xadrez completamente funcional que:

- ✅ Respeita todas as regras oficiais do xadrez
- ✅ Possui interface visual clara e intuitiva
- ✅ Implementa jogadas especiais (roque, en passant, promoção)
- ✅ Detecta xeque e xeque-mate automaticamente
- ✅ Valida todos os movimentos antes de executá-los
- ✅ Mantém histórico de peças capturadas
- ✅ Alterna corretamente entre jogadores

## 🚀 Como Executar

1. **Pré-requisitos**:
   - .NET 9.0 SDK instalado
   - Terminal/Console

2. **Execução**:
   ```bash
   # Clone o repositório
   git clone https://github.com/LeonardoAbib/ProjetoXadrez.git
   
   # Entre na pasta do projeto
   cd ProjetoXadrez
   
   # Execute o jogo
   dotnet run
   ```

## 👨‍💻 Desenvolvedor

**Leonardo Abib** - Desenvolvido como projeto educacional para demonstrar conceitos avançados de programação orientada a objetos em C#.

---

*Este projeto foi desenvolvido com foco educacional, demonstrando a implementação de um sistema complexo usando boas práticas de programação orientada a objetos.*
