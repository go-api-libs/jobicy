To install the library, use the following command:

```shell
go get github.com/go-api-libs/jobicy/pkg/jobicy
```


### Example: 

```go
package main

import (
	"context"

	"github.com/go-api-libs/jobicy/pkg/jobicy"
)

func main() {
	c, err := jobicy.NewClient()
	if err != nil {
		panic(err)
	}

	ctx := context.Background()
	jobsList, err := c.ListRemoteJobs(ctx, &jobicy.ListRemoteJobsParams{
		Count:    20,
		Geo:      "usa",
		Industry: "marketing",
		Tag:      "seo",
	})
	if err != nil {
		panic(err)
	}

	// Use jobsList object
}

```
