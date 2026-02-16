# scoop-reed

Scoop bucket for [reed](https://github.com/AzisK/Reed) — a CLI that reads text aloud using piper-tts.

## Installation

```powershell
scoop bucket add reed https://github.com/AzisK/scoop-reed
scoop install reed
```

## Usage

```powershell
# Read text directly
reed 'Hello, I will read this for you'

# Read from a file
reed -f article.txt

# Interactive mode
reed

# Save to WAV file
reed -o output.wav 'Save this'
```

## Update

```powershell
scoop update reed
```

## Uninstall

```powershell
scoop uninstall reed
scoop bucket rm reed
```

## Alternative installation

```powershell
# With uv (recommended)
uv tool install reedy

# With pip
pip install reedy
```
