## FAQ

### No prebuilt binaries found

You may find these in the error output:

```
npm ERR! command sh -c prebuild-install || node-gyp rebuild
npm ERR! prebuild-install warn install No prebuilt binaries found
```

This means that your nodejs version is either too high or too low that frida does not provide prebuilt binaries for it. You can always compile from the source by cloning [https://github.com/frida/frida.git](https://github.com/frida/frida), then follow the instructions of [frida-node](https://github.com/frida/frida-node) to install from source.

However, the easiest way is to change your nodejs runtime version. Usually LTS will be supported. 

On macOS and linux, You can use [nvm](https://github.com/nvm-sh/nvm) to easily deploy and switch different versions of nodejs. For example, on macOS with brew:

```bash
brew install nvm
nvm install --lts
nvm use --lts
```

On Windows, use the LTS installer from [nodejs](https://nodejs.org/en/download).

### Repacked app doesn't run or has black screen

Sometimes you wanna decrypt the app and resign it to run on an unjailbroken device. This scenario hasn't been heavily tested. 

Some of the apps consider this as a security threat, so their RASP ([Runtime application self-protection](https://en.wikipedia.org/wiki/Runtime_application_self-protection)) detect repacking by checking bundle id or code signature, etc. This may cause the app unable to run. The only way to handle this is to reverse engineer the RASP implementation case by case.

If you see such issues, I would suggest you to enable `get-task-allow` in the entitlement and debug the repacked app directly with lldb. Or, at least check `idevicecrashreport` to see if it's RASP that terminated the app itself.

And yeah, it's possible that bagbak rebuilt the decrypted binary with errors. In this case, I will try to fix them. But please debug first or at least give me some logs to check if it's the binary issue (not RASP).

### Deploy frida-server on rootless jailbreak

Try `run-frida-server` of my another project [fruity-frida](https://github.com/ChiChou/fruity-frida/)

### 中国大陆用户使用 npm

推荐使用镜像网站 https://npmmirror.com/