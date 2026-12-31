To install the library, use the following command:

```shell
go get github.com/go-api-libs/jobicy/pkg/jobicy
```

### Example: Search the jobs

```go
package main

import (
	"context"
	"fmt"

	"github.com/go-api-libs/jobicy/pkg/jobicy"
)

func main() {
	c, err := jobicy.NewClient()
	if err != nil {
		panic(err)
	}

	list, err := c.ListRemoteJobs(context.Background(), &jobicy.ListRemoteJobsParams{
		Count:    20,
		Geo:      "usa",
		Industry: "marketing",
		Tag:      "seo",
	})
	if err != nil {
		panic(err)
	}

	for _, job := range list.Jobs {
		fmt.Println(job.JobTitle, "at", job.CompanyName, job.URL.String())
	}
}
```
