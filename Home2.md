> Welcome to the SVT-AV1 wiki!

```powershell
PS D:\> git clone --mirror https://gitlab.com/AOMediaCodec/SVT-AV1.git
Cloning into bare repository 'SVT-AV1.git'...
remote: Enumerating objects: 56513, done.
remote: Counting objects: 100% (2300/2300), done.
remote: Compressing objects: 100% (696/696), done.
remote: Total 56513 (delta 1649), reused 2176 (delta 1590), pack-reused 54213 (from 1)
Receiving objects: 100% (56513/56513), 69.32 MiB | 19.62 MiB/s, done.
Resolving deltas: 100% (44973/44973), done.
PS D:\> cd .\SVT-AV1.git\
PS D:\SVT-AV1.git> git remote set-url --push origin https://github.com/thejjw/SVT-AV1.git
```

**repeat**
```powershell
PS D:\SVT-AV1.git> git fetch -p origin
PS D:\SVT-AV1.git> git push --mirror
```

---
The git fetch -p origin command fetches updates from the original repository, and git push --mirror pushes all changes, including branches and tags, to your GitHub repository.

By repeating step 3 periodically, you keep your GitHub repository synchronized with the original repository.