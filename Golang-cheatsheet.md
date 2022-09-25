# Setting up Golang Dev Environment

Use a [Golang version manager](https://github.com/stefanmaric/g). (~~update 2022/09: now [goner](https://github.com/syndbg/goenv/blob/master/INSTALL.md) seems better maintained, but buggy on M1~~)

```sh
curl -sSL https://git.io/g-install | sh -s -- zsh

# recommend to set another alias, like ggovm
```

Then install a Golang version:

```sh
g install latest
```

# Scaffolding Project

Create a git module

```sh
cd /path/to/repo/root/dir
go mod init github.com/accountName/repoName <-- `repoName` can only use [A-Za-z_]
```

Writing your first go

```go
package main // must be `main` for entry point which has a main() func

func main() {
}

```

Then you can run `go build`, which will by default output executable named as the module name.

But before building, you need -

Install dependencies. `-u` means [recursively install all dependencies](https://blogs.halodoc.io/go-modules-implementation/) required.

```sh
go get -u github.com/aws/aws-lambda-go/lambda
```

To eliminate redundant packages

```sh
go mod tidy
```

## Important - project layout (lambda flavor)

```
Root Directory
├── go.mod          <---- only one single go.mod for entire project, have `module github.com/accountName/repoName` on top
├── cmd             <---- all "main" entry point / executable source files
│   ├── lambda1
│   │   └── main.go <---- always `package main` on top
│   └── lambda2
│       └── main.go
└── pkg
    ├── pkg1
    │   └── pkg1.go <---- convention is `package pkg1` on top, i.e. same as the dir name
    └── pkg2
        └── pkg2.go

```

#### How to install dependencies

1. Go to top directory where `go.mod` resides
1. Run `go get ./...`

#### How to import

To import a function from pkg2:
1. Capitalize the function name to make it exportable 
1. Add `import "github.com/accountName/repoName/pkg/pkg2"`

#### How to build

1. Go to `go.mod` directory
1. Run `go build ./cmd/lambda1`, then run for lambda2, lambda3, ... repetitively. This is important because each `go build` only outputs one executable.

# How to simulate `enum` like that in Python or TypeScript

See [this SO answer](https://stackoverflow.com/a/71934535/9814131). It's not perfect can't prevent other value sometimes, but can give compile error sometimes.


# What is `context`

[Great beginner explanation](https://www.youtube.com/watch?v=yXmPkSNByjY).

[Another not bad one](https://www.youtube.com/watch?v=mgJMIZsWfB4)


# How goroutine and `channel` works, and more

[Freecodecamp: Golang in 7 hours](https://www.youtube.com/watch?v=YS4e4q9oBaU)

[A getting started guide for Go newcomers (2019), as a Github README.md](https://github.com/alco/gostart)


# Reference

- [Running lambda in Golang](https://docs.aws.amazon.com/lambda/latest/dg/golang-handler.html)
