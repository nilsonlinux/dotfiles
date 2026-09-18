# dotfiles

Archlinux - Umbriel - Noctalia V5

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7c2db3ee-9669-4210-b936-a7bb644aed91" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/709fd9af-bb42-4be1-9f5e-c360220920f2" />

```sh
sudo pacman -S flatpak bazaar kitty fish starship fastfetch noctalia spotify-launcher discord gpu-screen-recorder accountsservice power-profiles-daemon eartag ttf-firacode-nerd base-devel git pacman-contrib
```

```sh 
chsh -s $(which fish)
```

```sh 
git clone https://aur.archlinux.org/paru.git
```

`cd paru`
`makepkg -si`

```sh
paru noctalia-greeter umbriel-git xdg-desktop-portal-umbriel-git whatsapp-linux-desktop-bin
```
- Alteração no arquivo do Greetd

```sh
sudo nano /etc/greetd/config.toml
```
- Comente a linha command e adicione esse comando abaixo ou substitua. 
```sh
command = "noctalia-greeter-compositor"
```

- paccache (Limpeza do sistema de forma automátoca) Ativar a limpeza automática semanal
```shsudo systemctl enable --now paccache.timer```