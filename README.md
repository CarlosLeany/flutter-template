# flutter_template

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

Estrutura de Pastas: Feature-First + Clean Architecture

lib/
├── core/                        # Tudo que é compartilhado (Global)
│   ├── common_widgets/          # Botões, inputs e componentes padrão do seu Design System
│   ├── constants/               # Cores, tamanhos, strings e chaves de API
│   ├── network/                 # Configuração do Dio, Interceptors e Clientes HTTP
│   ├── router/                  # Configuração central do GoRouter
│   ├── theme/                   # Definições de Dark/Light Mode
│   └── utils/                   # Helpers, extensões (ex: formatar data) e validators
│
├── features/                    # Cada funcionalidade vive aqui dentro
│   ├── auth/                    # Exemplo: Funcionalidade de Login/Cadastro
│   │   ├── data/                # Implementações reais
│   │   │   ├── datasources/     # Chamadas de API ou Local Storage (Hive/Isar)
│   │   │   ├── models/          # Modelos JSON/Freezed (DTOs)
│   │   │   └── repositories/    # Implementação dos contratos do Domain
│   │   ├── domain/              # Camada de Regras de Negócio (Pura)
│   │   │   ├── entities/        # Classes de dados simples (sem lógica de JSON)
│   │   │   ├── repositories/    # Contratos/Interfaces (Abstrações)
│   │   │   └── usecases/        # O que o app faz (ex: LoginWithEmailUseCase)
│   │   └── presentation/        # O que o usuário vê e interage
│   │       ├── bloc/            # Gerenciamento de Estado (BLoC ou Riverpod)
│   │       ├── pages/           # As telas propriamente ditas
│   │       └── widgets/         # Widgets específicos desta funcionalidade
│   │
│   └── home/                    # Outra feature seguindo o mesmo padrão...
│
├── l10n/                        # Arquivos de tradução (Internationalization)
└── main.dart                    # Ponto de entrada (Inicializa Firebase, Injeção, etc)