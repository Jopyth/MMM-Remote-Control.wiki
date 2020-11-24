# Update

## Automatic Update
### Update Menu
From the update menu, you can click in the MMM-Remote-Control to access the latest update available.

### With `installer.sh`
You can also use the `installer.sh` file, available when you download Remote Control repository.

## Manual Installation
### Download with `git pull`
1. Go to you Remote Control installation
```bash
cd ~/MagicMirror/modules/MMM-Remote-Control # adapt directory if you are using a different one
```

2. Use `git pull` and install dependencies
```bash
git pull
npm install
```
Note: If you get an error, please try using `git reset --hard` and try again.

### Download source code or with `git clone`
1. Go to you MagicMirror modules folder
```bash
cd ~/MagicMirror/modules # adapt directory if you are using a different one
```

2. Erase the MMM-Remote-Control folder
```bash
rmdir -r MMM-Remote-Control
```

3. Install following the [Installation](https://github.com/Jopyth/MMM-Remote-Control/wiki/Installation) wiki.