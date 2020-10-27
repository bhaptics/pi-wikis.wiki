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
    ```

- #### file sharing
  - install netatalk
    ```
    sudo apt-get install netatalk
    ```  
  - find pi's ip
    ```
    ifconfig
    ```
    if error occurred, edit afp.conf
    ```
    sudo nano /etc/netatalk/afp.conf
    ```
    ```
    ; [Homes] to [Homes]
    ; basedir regex = /xxxx to basedir regex = /home
    ```
- #### oh-my-zsh - https://github.com/ohmyzsh/ohmyzsh/wiki
  - #### install zsh
    ```
    sudo apt-get install zsh -y
    ```
  - #### make it as default shell
    ```
    chsh -s $(which zsh)
    ```
  - #### install oh-my-zsh
    ```
    sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
    ```
  - #### theme to powerlevel10k - https://github.com/romkatv/powerlevel10k
    ```
    git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k
    nano ~/.zshrc
    ZSH_THEME="robbyrussell" to ZSH_THEME="powerlevel10k/powerlevel10k"
    sudo reboot(p10k configuraion will start automatically)
    ```
  - #### amend path
    ```
    nano ~/.zshrc
    # If you come from bash you might have to change your $PATH.
    # export PATH=$HOME/bin:/usr/local/bin:$PATH
    export PATH=/sbin:$PATH
    ```
    if needs to add nvm
    ```
    export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s 
    "${XDG_CONFIG_HOME}/nvm")"
    [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
    ```

#### Etc
- [raspberry pi time machine](https://gregology.net/2018/09/raspberry-pi-time-machine/)
- [change default shell](https://www.cyberciti.biz/faq/change-my-default-shell-in-linux-using-chsh/)
