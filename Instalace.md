Je popsána instalace pro systému založené na Debianu - Debian, Ubuntu, Raspbian, atd.

## Příprava prostředí
### Instalace Gitu

`sudo apt-get install git`

### Instalace PHP
Tohu vyžaduje verzi PHP alespoň 7.4

`sudo apt-get install php`

`sudo apt-get install php-intl php-json php-mbstring php-mysqli php-pdo php-pdo-mysql php-zip php-sockets`

### Instalace Composeru
Composer je nástroj pro správu závislostí PHP aplikací, více informací najdete na stránkách [Composeru](https://getcomposer.org/)

`php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"`

`php composer-setup.php`

`php -r "unlink('composer-setup.php');"`

## Stažení a Instalace Tohu

`git clone https://github.com/open-source-knihovna/tohu.git`

`cd tohu`

`./composer.phar install`







