# Shell

**Shell** ist ein fertiges grafisches Framework eines Handelsterminals mit vollständig offenem C#-Quellcode. Es ist mit [Avalonia](https://avaloniaui.net/) gebaut und läuft unter Windows, Linux und macOS.

Sie müssen keine Zeit mit der Erstellung einer GUI (grafische Benutzeroberfläche) verbringen: die Verbindung zu Datenquellen, Tabellen für Portfolios, Instrumente, Orders und Trades, Charts, Tests auf historischen Daten, die Optimierung von Parametern und das Arbeitsprotokoll sind bereits enthalten. Es bleibt nur, die Strategie selbst zu schreiben.

![Kerzen und Ausführungen an den Kreuzungspunkten](../images/shell-backtest-chart-00.png)

## Hauptfunktionen

1. Vollständiger Quellcode, geeignet für eigene Handelsroboter und individuelle Lösungen.
2. **Unterstützung für mehr als 70 Verbindungen** zu Börsen und Brokern über [Konnektoren](api/connectors.md).
3. Wechseln Sie oben zwischen [Allgemein](shell/user_interface/common.md), [Echtzeit](shell/user_interface/real_time.md) und [Emulation](shell/user_interface/emulation.md). Unter [Protokolle](shell/user_interface/log.md) finden Sie unten die Meldungen der Strategie.
4. Eine flexible Oberfläche: Alle Panels innerhalb eines Arbeitsbereichs können verschoben, geteilt, in ein eigenes Fenster abgekoppelt und wieder angedockt werden. Die Anordnung wird zwischen den Starts gespeichert.
5. Tests von Strategien auf historischen Daten mit Statistik, Trade-Chart und Equity-Kurve.
6. [Optimierung](shell/user_interface/optimization.md) - Durchlaufen der Strategieparameter auf derselben Historie.
7. Speichern und Wiederherstellen von Strategieeinstellungen, einschließlich der Risikoregeln.
8. Paralleler Start mehrerer Strategien: Jede lebt ihr eigenes Leben und hat eigene Orders, Trades und Statistiken.
9. Start von Strategien, die im [Designer](designer.md) erstellt wurden, ohne Code zu schreiben.
10. [Fernsteuerung](shell/remote_control.md) - Starten und Stoppen von Strategien über die Website oder den Telegram-Bot.

## Mitgelieferte Strategien

Shell wird mit vier Strategien ausgeliefert, die direkt nach dem Start ausgeführt werden können:

| Strategie | Was sie tut |
|---|---|
| **SMA-Strategie** | Kreuzung des kurzen und des langen gleitenden Durchschnitts |
| **SMA-Index-Strategie** | dasselbe, aber auf einem synthetischen Instrument, das durch einen Ausdruck definiert ist |
| **StairsTrend-Strategie** | Einstieg mit dem Trend nach mehreren Kerzen in Folge in eine Richtung |
| **StairsCountertrend-Strategie** | Einstieg gegen den Trend in derselben Situation |

Im Paket mit Designer befinden sich am Ende der Liste der **Vorlagen** auch **C#**, **F#** und **Python**. Wählen Sie eine Sprache aus, um eine Strategie direkt in Shell zu schreiben. Für den ersten Rücktest ohne Änderung des Codes wählen Sie **SMA-Strategie** und öffnen [Emulation](shell/user_interface/emulation.md).

## Empfohlene Inhalte

[Shell installieren](shell/installing_shell.md)

[Schnellstart](shell/quick_start.md)

[Strategien in Shell debuggen](shell/create_strategy.md)
