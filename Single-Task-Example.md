### Background

This is an example of building a `Workflow` that consists of a single `Task` using the perl SDK.  `Task`s represent some work that you want to get done.  `Task`s can have inputs and produce outputs, but they don't have to, and in this example we neglect inputs and outputs.  `Task`s represent the work to be done, but it is the job of the `Method`s to describe how a `Task` should be completed.  A `Task` contains a list of `Methods` to try.  When the `Task` is executed, these `Method`s are attempted in order until one succeeds or they all fail.

### Example

Since a `Task` represents work to be done, and not how the work should be done, it's easy to define.  In fact, it only requires a name.

```perl
use Ptero::Builder::Task;

my $some_task = Ptero::Builder::Task->new(
    name => "SomeTask",
);
```

To add a `Method` to a task, you can use the `->add_method` method like below.

```perl
use Ptero::Builder::Job;

my $some_method = Ptero::Builder::Job->new(
    name => "SomeMethod",
    service_url => "http://shell-command.example.com/v1",
    parameters => {
        commandLine => [
            'ptero-perl-subroutine-wrapper',
            '--package' => 'Ptero::Test::Commands',
            '--subroutine' => 'echo_command'
        ],
        environment => get_environment(),
        user => $ENV{USER},
        workingDirectory => '/tmp'
    },
);

$some_task->add_method($some_method);
```

