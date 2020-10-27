- #### Git
  - install 
    ```
    sudo apt install git -y
    ```
  - credential (to use github)
    - make .ssh folder in pi
      ```
      mkdir ~/.ssh/
      ```
    - copy ssh to pi
      ```
      scp ~/.ssh/id_ed25519 pi@raspberrypi.local:~/.ssh
      scp ~/.ssh/id_ed25519.pub pi@raspberrypi.local:~/.ssh
      ```
- #### node
  - install [nvm](https://github.com/nvm-sh/nvm)
    ```
    curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.36.0/install.sh | bash
    ```
  - check, install, check then use
    ```
    nvm ls-remote
    nvm install 10
    nvm install 12 (if want)
    nvm use 10
    node -v
    npm -v