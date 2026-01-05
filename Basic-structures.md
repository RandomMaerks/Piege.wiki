There are two fundamental structures of any Piège code: an input-output instructor, and a math operator.

The input-output instructor tells the interpreter from which source to import data and to which destination to export. Usually, an input source is not necessary if the input values are hardcoded into the program. Output can go to the interpreter itself or an external file. This instructor must be called first using the syntax `io{ ... };`.

The math operator handles all mathematical operations. It is called using the syntax `op{ ... };` and can be called multiple times.