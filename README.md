# nautilus-baobab

## English

A simple [Nautilus](https://gitlab.gnome.org/GNOME/nautilus) extension that adds an item to the folder's context menu (right-click on empty space) to open the current directory in [Baobab](https://gitlab.gnome.org/GNOME/baobab) (GNOME Disk Usage Analyzer).

### Features

- Adds "Open with Disk Usage Analyzer" to the context menu when right-clicking on empty space inside a folder.
- Opens Baobab directly at the clicked directory.
- Multilingual menu label (English, Portuguese, Spanish, French, German, Italian, Russian, Chinese, Japanese), detected automatically from the system locale.

### Requirements

- [`nautilus-python`](https://gitlab.gnome.org/GNOME/nautilus-python) (`python-nautilus` on Arch)
- [`baobab`](https://gitlab.gnome.org/GNOME/baobab)

### Installation

#### Manual

```bash
mkdir -p ~/.local/share/nautilus-python/extensions/
cp nautilus-baobab.py ~/.local/share/nautilus-python/extensions/
nautilus -q
```

#### Arch Linux (PKGBUILD)

```bash
makepkg -si
nautilus -q
```

### Usage

Right-click on empty space inside any folder in Nautilus and select **Open with Disk Usage Analyzer**.

### License

MIT — see [LICENSE](LICENSE) for details.

---

## Português

Uma extensão simples para o [Nautilus](https://gitlab.gnome.org/GNOME/nautilus) que adiciona um item ao menu de contexto da pasta (clique com o botão direito em área vazia) para abrir o diretório atual no [Baobab](https://gitlab.gnome.org/GNOME/baobab) (Analisador de Uso de Disco do GNOME).

### Funcionalidades

- Adiciona "Abrir com Analisador de Uso de Disco" ao menu de contexto ao clicar com o botão direito em área vazia dentro de uma pasta.
- Abre o Baobab diretamente no diretório clicado.
- Rótulo do menu multilíngue (inglês, português, espanhol, francês, alemão, italiano, russo, chinês, japonês), detectado automaticamente a partir do idioma do sistema.

### Requisitos

- [`nautilus-python`](https://gitlab.gnome.org/GNOME/nautilus-python) (`python-nautilus` no Arch)
- [`baobab`](https://gitlab.gnome.org/GNOME/baobab)

### Instalação

#### Manual

```bash
mkdir -p ~/.local/share/nautilus-python/extensions/
cp nautilus-baobab.py ~/.local/share/nautilus-python/extensions/
nautilus -q
```

#### Arch Linux (PKGBUILD)

```bash
makepkg -si
nautilus -q
```

### Uso

Clique com o botão direito em uma área vazia dentro de qualquer pasta no Nautilus e selecione **Abrir com Analisador de Uso de Disco**.

### Licença

MIT — veja [LICENSE](LICENSE) para mais detalhes.