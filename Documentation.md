## Usage

Press the "Use this template" button on the main page of this repo. That will let you create a new repo with the same files as this one.

Once you've created a new repo, you'll need to modify it so it is a separate Julia package from this one. For this, I use `sed`.

### Set package name

Replace PKGNAME with the name you chose. I'll use CoolJuliaPackage as an example.
```shell
find . -type f -not -path "./.git/*" -exec sed -i -e 's/PKGNAME/CoolJuliaPackage/g' '{}' \;
git mv src/PKGNAME.jl src/CoolJuliaPackage.jl
```


### Set package UUID.

Choose a package UUID.
```shell
e=`julia -e "import UUIDs; println(UUIDs.uuid4())"`
```

Replace PKGNAME.jl's UUID with the one you choose.
```shell
find . -type f -exec sed -i -e 's/00000000-0000-0000-0000-123456789010/$e/g' '{}' \;
```