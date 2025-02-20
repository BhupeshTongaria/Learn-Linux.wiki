---

# Perl Tutorial

## 1. Introduction to Perl

Perl scripts usually start with the following line to indicate the interpreter:

```perl
#!/usr/bin/perl
```

The `#!/usr/bin/perl` line tells the system to use the Perl interpreter located at `/usr/bin/perl`.

### How to run the scripts from a bash terminal 
```perl
   perl script_name.pl
```

## 2. Variables

### Scalar Variables
Scalars hold single values such as numbers or strings. They are prefixed with `$`.

```perl
my $name = "John";
my $age = 25;
my $pi = 3.14159;

print "My name is $name, and I am $age years old.\n";
```

### Arrays
Arrays hold ordered lists of scalars and are prefixed with `@`.

```perl
my @colors = ("red", "blue", "green");

# Access array elements
print "First color: $colors[0]\n";

# Add an element to the array
push(@colors, "yellow");

# Loop through an array
foreach my $color (@colors) {
    print "$color\n";
}
```

### Hashes
Hashes hold key-value pairs and are prefixed with `%`.

```perl
my %ages = ("John" => 25, "Jane" => 30, "Paul" => 28);

# Access hash elements
print "John's age: $ages{John}\n";

# Add a new key-value pair
$ages{"Lisa"} = 22;

# Loop through the hash
while (my ($name, $age) = each(%ages)) {
    print "$name is $age years old.\n";
}
```

## 3. Control Structures

### Conditional Statements

```perl
my $age = 25;

if ($age < 18) {
    print "You are a minor.\n";
} elsif ($age < 65) {
    print "You are an adult.\n";
} else {
    print "You are a senior.\n";
}
```

### Loops

#### `while` Loop

```perl
my $count = 0;
while ($count < 5) {
    print "Count: $count\n";
    $count++;
}
```

#### `for` Loop

```perl
for (my $i = 0; $i < 5; $i++) {
    print "Iteration: $i\n";
}
```

#### `foreach` Loop

```perl
my @names = ("John", "Jane", "Paul");
foreach my $name (@names) {
    print "Hello, $name!\n";
}
```

## 4. Subroutines (Functions)

Subroutines in Perl allow you to group reusable code.

```perl
sub greet {
    my ($name) = @_;
    print "Hello, $name!\n";
}

# Call the subroutine
greet("John");
```

### Returning Values

```perl
sub add {
    my ($a, $b) = @_;
    return $a + $b;
}

my $result = add(5, 7);
print "Result: $result\n";
```

## 5. Regular Expressions

Perl is excellent for pattern matching using regular expressions.

### Simple Matching

```perl
my $text = "Hello World!";
if ($text =~ /World/) {
    print "Found 'World' in the text!\n";
}
```

### Substitution

```perl
my $text = "John is learning Perl.";
$text =~ s/John/Jane/;  # Replace 'John' with 'Jane'
print "$text\n";  # Output: "Jane is learning Perl."
```

### Extracting Information

```perl
my $text = "My phone number is 123-456-7890.";
if ($text =~ /(\d{3})-(\d{3})-(\d{4})/) {
    print "Area code: $1, Phone number: $2-$3\n";
}
```

## 6. File Handling

### Reading from a File

```perl
open(my $fh, '<', 'file.txt') or die "Cannot open file: $!";
while (my $line = <$fh>) {
    print $line;
}
close($fh);
```

### Writing to a File

```perl
open(my $fh, '>', 'output.txt') or die "Cannot open file: $!";
print $fh "This is a test.\n";
close($fh);
```

## 7. Using Modules

Perl allows the use of many modules. You can import them as shown below:

```perl
use File::Copy qw(move);

move("source.txt", "destination.txt") or die "File cannot be moved: $!";
```

You can install more modules from [CPAN](https://www.cpan.org/) (Comprehensive Perl Archive Network).

## 8. Useful Built-in Functions

- **`chomp`**: Removes trailing newline from a string.
- **`split`**: Splits a string into an array.
- **`join`**: Joins an array into a string.
- **`push`**: Adds elements to the end of an array.
- **`pop`**: Removes the last element of an array.
- **`shift`**: Removes the first element of an array.
- **`unshift`**: Adds elements to the beginning of an array.

## Example Program: File Word Counter

Here’s an example program to count the words in a file:

```perl
use strict;
use warnings;

my $filename = 'file.txt';
open(my $fh, '<', $filename) or die "Cannot open file: $!";

my %word_count;
while (my $line = <$fh>) {
    chomp($line);
    my @words = split(/\s+/, $line);
    foreach my $word (@words) {
        $word =~ s/[^\w]//g;  # Remove punctuation
        $word_count{lc($word)}++;
    }
}
close($fh);

foreach my $word (sort keys %word_count) {
    print "$word: $word_count{$word}\n";
}
```

---

This format should be easy to copy-paste into a Git wiki page and should display well. Each section is clearly separated by headers, and the code is formatted within code blocks for clarity. Let me know if you need further changes!