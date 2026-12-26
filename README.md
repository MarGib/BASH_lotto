# BASH_lotto

A Bash script that simulates Polish Lotto draws (6 numbers out of 49) and counts how often your numbers would have matched. The prompts are in Polish.

*Skrypt Bash symulujący losowania Lotto 6 z 49 i zliczający trafienia.*

## Usage

```bash
bash lotto2.sh
```

Enter your six numbers separated by spaces, then the number of draws. The script prints every draw, followed by a summary of how many draws matched one to six numbers.

![Result of 10,000 simulated draws](skrypt%20lotto%2010000%20losowan.png)

## Requirements

Bash and `shuf` from GNU coreutils. On macOS, install `coreutils` with Homebrew and make `shuf` available in your `PATH`.
