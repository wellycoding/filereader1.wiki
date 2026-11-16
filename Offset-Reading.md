At line 52, you will see 

`void static ReadFileFrom(const std::string filePath, int chunkSize, int startOffset) {`
	`if (chunkSize <= 0) return;`
	`skipLine();`
	`std::ifstream inFile(filePath, std::ios::binary);`
	`if (!inFile) {`
		`std::cerr << "Error: could not open file." << std::endl;`
		`return;`
	`}`
	`inFile.seekg(startOffset);`
	`std::vector<char> buffer(static_cast<size_t>(chunkSize) + 1);`
	`if (inFile.read(buffer.data(), static_cast<std::streamsize>(chunkSize))) {`
		`if (inFile.get() == ' ' && ICD) { `
			`inFile.ignore(1);`
		`}`
		`int nextCharacter = inFile.peek();`
		`if (nextCharacter == EOF) return;`
		`if (static_cast<char>(nextCharacter) == '_' && ICD) {`
			`inFile.ignore(1);`
		`}`
		`buffer[chunkSize] = '\0'; // null terminator`
		`std::cout << "Chunk: " << buffer.data() << std::endl;`
	`}`
`}`


This functions returns nothing.
This function starts off at X number of bytes (characters) off from the start before reading. 
It will read until it completes the row and discards any useless or conjunction data. (You can toggle it off by adding a "!" behind the `ICD`)