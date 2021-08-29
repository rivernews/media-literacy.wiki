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

# What is `context`

[Great beginner explanation](https://www.youtube.com/watch?v=yXmPkSNByjY).

[Another not bad one](https://www.youtube.com/watch?v=mgJMIZsWfB4)


# How goroutine and `channel` works, and more

[Freecodecamp: Golang in 7 hours](https://www.youtube.com/watch?v=YS4e4q9oBaU)

[A getting started guide for Go newcomers (2019), as a Github README.md](https://github.com/alco/gostart)


# Reference

- [Running lambda in Golang](https://docs.aws.amazon.com/lambda/latest/dg/golang-handler.html)
