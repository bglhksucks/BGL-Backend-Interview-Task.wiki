# BGL Backend Engineering Interview

The technical interview is of two parts, a take home task with several degrees of freedom and an on-site pairing during which we will deploy your application into our development cloud environment.

### Take home task

We'd like you to familiarize yourself with a small, but foundational part of our tech stack. This task should not take a lot of time but ensures that we're on the same page when you onboard and we have the basics covered on which we will be building upon during your first weeks.

This task can be completed in JS/TS or Go. We recommend Go as it is a simple language that makes it easy to create value and become productive fast. Install the Go tools with `brew install go` on MacOS or follow instructions under https://golang.org/dl/.

Create an http webserver, we recommend [Go-Chi](https://github.com/go-chi/chi) as the framework but you can use whatever you like.

Application requirements:

- fetch a BTCUSD pair from any publicly available API, once per minute
- periodically store the exchange rate in a sensible database of your choice
- implement API handlers against the database
  * get the last price
  * get the price at a given timestamp, come up with a way to serve a price if you don't have price at the requested second
  * compute the average price in a time range

The handlers should be sufficiently tested. We recommend [testify](https://github.com/stretchr/testify) and [testfixtures](https://github.com/go-testfixtures/testfixtures) packages.

Add a `Dockerfile` and make sure we can reproduce your build with

```
docker build -t test-server .
docker run --rm -p 80:80 test-server
```
Please also outline the basic steps in a `README.md` file and show how to query the endpoints with `curl`.

### On-site Deployment

After you've submitted your source code and we deem it to be of sufficient quality, we will invite you for a pairing session that will expose you to our delivery pipeline and cloud environment. We will work together for 30-60 minutes to see how we can deploy your app into our dev cloud environment. During this session you'll see our tool chain and experience how we work and deliver. We're interested in your questions and feedback during this session and it should be a fun and interesting experience for you.
