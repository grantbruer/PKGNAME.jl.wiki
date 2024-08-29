## Usage

Press the "Use this template" button on the main page of this repo. That will let you create a new repo with the same files as this one.

Once you've created a new repo, you'll need to modify it so it is a separate Julia package from this one. For this, I use `sed`.

### Set package name.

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

### Set author name and address.

The default author name is the typical name "Grant Bruer", but you may want to change that to something like "Different Person".
```shell
find . -type f -exec sed -i -e 's/Grant Bruer/Different Person/g' '{}' \;
```

Similarly, the default author email address may need to be changed as well.
```shell
find . -type f -exec sed -i -e 's/gbruer15@gmail.com/differentperson11@mymail.com/g' '{}' \;
```

### Set repository owner.

You may want to change the username for the repository owner. The default is a classic "gbruer15".
```shell
find . -type f -exec sed -i -e 's/gbruer15/differentperson232/g' '{}' \;
```
