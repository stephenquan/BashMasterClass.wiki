This article is about Bash's indirection syntax: `${!VARIABLE}`. The exclamation point tells Bash to expand the value of `VARIABLE` twice. For example

```bash
VARIABLE=aa
aa=bb
echo ${VARIABLE} # Outputs: aa
echo ${!VARIABLE} # Outputs: bb
```

Whilst this is already cool, we often want to go further and come up with more sophisticated expansion, for example, it would be cool if we could do something like this:

```bash
ARCH=X86
APP_NAME_X86=Calc.exe
APP_NAME_MACOS=Calc.app
APP_NAME_LINUX=Calc
APP_NAME=${!APP_NAME_${ARCH}} # Error, but, we would want it to be Calc.exe
```

The error `${!APP_NAME_${ARCH}}: bad substitution` occurs because Bash's indirection syntax expects everything following the exclamation point to be exactly the name of the variable itself. However, you can work around this limitation. An interesting feature, however, the Bash's indirection syntax will also work on special argument variables, such as $1, $2, etc. Putting this together, we can come up with a Bash `deref` function:

```bash
function deref {
  echo ${!1}
}

ARCH=X86
APP_NAME_X86=Calc.exe
APP_NAME_MACOS=Calc.app
APP_NAME_LINUX=Calc
deref APP_NAME_${ARCH} # Outputs: Calc.exe
```

A cool thing about implementing Bash indirection as a function, is, you can call it nested manner to expand your variable as many times as you want:

```bash
AA=BB
BB=CC
CC=Hello
echo ${AA} # Outputs: BB
deref ${AA} # Outputs: CC
deref $(deref ${AA}) # Outputs: Hello
```
