# Setting up Golang Dev Environment

```sh
curl -sSL https://git.io/g-install | sh -s -- zsh
```

# Scaffolding Project

Create a git module

```sh
cd /path/to/repo/root/dir
go mod init github.com/accountName/repoName
```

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


# What is `context`

[Great beginner explanation](https://www.youtube.com/watch?v=yXmPkSNByjY).

[Another not bad one](https://www.youtube.com/watch?v=mgJMIZsWfB4)


# How goroutine and `channel` works, and more

[Freecodecamp: Golang in 7 hours](https://www.youtube.com/watch?v=YS4e4q9oBaU)

[A getting started guide for Go newcomers (2019), as a Github README.md](https://github.com/alco/gostart)


# Reference

- [Running lambda in Golang](https://docs.aws.amazon.com/lambda/latest/dg/golang-handler.html)
