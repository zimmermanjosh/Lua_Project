# Installation notes

## check lua installation

    open terminal
    
    ** type commands:
    
    is lua installed -> check version

    ** `lua -v`
    
    (check for brew installation)
    
    ** `brew --version`

    ---
    specific for Mac Book Pro installation use `brew` 

    (need to install brew?)
    
    ** `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
    --
    
    (install lua w/ brew)
    
    ** `brew install lua`

    (check installation complete)

    ** `lua -v`

    ---
    (suggested installation after install)
    ** `brew install luarocks`
    ---

## install nvm

    ** `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash`

## install node

    (Install Node 20)
    ** nvm install 20

    (Use it)
    ** nvm use 20

    (Make it default)
    ** nvm alias default 20

    (Verify)
    ** node -v

## prefered ide installation (vscode)

    (vscode installation via terminal)
    
    ** `brew install --cask visual-studio-code`

    (open vscode via terminal)

    ** `code`

## vscode plugins

    theme: `Alt Catppuccin for VSCode`[https://marketplace.visualstudio.com/items?itemName=dooez.alt-catppuccin-vsc]
    plugins: 
        - Code Runner:[https://marketplace.visualstudio.com/items?itemName=formulahendry.code-runner]
        - In Your Face:[https://marketplace.visualstudio.com/items?itemName=VirejDasani.in-your-face]
        - Lua:[https://marketplace.visualstudio.com/items?itemName=sumneko.lua]
        - markdownlint:[https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint]
        - styLua:[https://marketplace.visualstudio.com/items?itemName=JohnnyMorganz.stylua]
        - Prettier:[https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode]
        - claude-code:[brew install claude-code]