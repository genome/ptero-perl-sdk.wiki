Building off of the concepts covered in the [previous example](https://github.com/genome/ptero-perl-sdk/wiki/Single-Task-Example), this example will cover how to take advantage of inputs and outputs in your workflows using the Perl SDK.

### Background

Inputs and outputs in PTero are stored as JSON by the workflow service.  They therefore can be anything that can be encoded into JSON.  Inputs and outputs have names, as they are stored as key:value pairs.  Since they are persisted in a Postgres database, they tend to be small.  Instead of saving the contents of large files, we usually store a file path on a shared file system or a URI to a data resource.

Inputs and outputs are associated with `Task`s in PTero, not with `Method`s.  Each `Method` in a `Task` is provided the same inputs, and the first successful `Method` will be able to set the outputs.  When a `Job` (a type of `Method`) is executed, an environment variable is added to the environment of the `Job` named `PTERO_WORKFLOW_EXECUTION_URL`.  This url can be used to GET inputs and PATCH outputs.

As we saw in the [previous example](https://github.com/genome/ptero-perl-sdk/wiki/Single-Task-Example), inputs and outputs are optional in PTero and can be neglected if you wish.

### Example

The `ptero-perl-subroutine-wrapper` executable that ships with the Perl SDK handles inputs and outputs for you.  It will provide the inputs as arguments to the subroutine and expect the return value of the subroutine to be a HASHREF representing the outputs.  To illustrate this, we define two subroutines that expect inputs and return outputs.

... <work in progress>

