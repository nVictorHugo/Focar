# Focar: Pomodoro timer para Windows (WPF / .NET 8)

![.NET 8](https://img.shields.io/badge/.NET-8-512BD4?logo=dotnet&logoColor=white)
![WPF](https://img.shields.io/badge/WPF-MVVM-0078D4?logo=windows&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

O **Focar** é um aplicativo desktop de **Pomodoro** para Windows, feito em **C# / WPF** com **MVVM** e **Material Design**.
Ele alterna ciclos de foco e pausa, grava cada sessão num banco **SQLite** local e mostra um relatório do que você estudou ou trabalhou.

## Funcionalidades

- Ciclos de **foco**, **pausa curta** e **pausa longa** (a pausa longa vem a cada N ciclos)
- Tempos e número de ciclos configuráveis, salvos entre execuções
- Iniciar, pausar, reiniciar e pular a sessão atual
- Barra de progresso e contador de ciclos (ex.: "Ciclo 2 de 4")
- Alerta sonoro ao fim de cada sessão
- **Histórico** de sessões em SQLite (`%LOCALAPPDATA%\Focar\pomodoro.db`)
- **Relatório** com filtros, total de registros e exclusão de registros

## Tecnologias

| Camada | Uso |
|---|---|
| Interface | WPF, [MaterialDesignThemes](https://github.com/MaterialDesignInXAML/MaterialDesignInXamlToolkit) |
| MVVM | [CommunityToolkit.Mvvm](https://learn.microsoft.com/dotnet/communitytoolkit/mvvm/) (`ObservableProperty`, `RelayCommand`) |
| Dados | Microsoft.Data.Sqlite |
| Áudio | NAudio |

## Estrutura

```
Focar/
  Data/         PomodoroRepositorio (SQLite: sessões e configurações)
  Models/       PomodoroSessao, PomodoroRegistroExibicao
  ViewModels/   PomodoroViewModel, PomodoroRelatorioViewModel
  Views/        PomodoroWindow, PomodoroRelatorioWindow
  Services/     AudioService
  Helpers/      mensagens de foco e descanso
```

## Como executar

Pré-requisitos: Windows e [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

```bash
git clone https://github.com/nVictorHugo/Focar.git
cd Focar
dotnet run --project Focar
```

Ou abra o `Focar.sln` no Visual Studio 2022 e pressione **F5**.

## Autor

**Victor Hugo Martins Santos**: [LinkedIn](https://www.linkedin.com/in/victorhugoms/) · [GitHub](https://github.com/nVictorHugo)

---

<sub>**English:** Focar is a Pomodoro timer for Windows built with C#, WPF, MVVM, Material Design and SQLite. It tracks focus and break cycles and keeps a local history report of your sessions.</sub>
