
### GNU/Linux
First of all you will need to install few packages using your package manager.
You will need:
- nasm
- mtools
- make
- curl
- other:

| Debian / Ubuntu Linux | Arch Linux |
|-----------------------|------------|
| libfl2                | flex       |
| libmpc3               | libmpc     |

Next up is downloading and running the `configure.sh` script supplying it with flags and arguments:
- `-w <workspace directory>` - directory where you cloned the [MicrOS](https://github.com/Tearth/MicrOS) repo,
- `-t <number of threads>` - specify a number of threads to use when compiling MicrOS (optional)
```
$ curl -LO https://raw.githubusercontent.com/jaenek/MicrOS-DevTools/master/configure.sh
$ chmod +x configure.sh
$ ./configure.sh -w <workspace directory>
```
It will ask for sudo permission beacause it needs to install the cross complier to `/opt/` directory.