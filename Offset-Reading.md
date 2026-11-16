At line 52, you will see 

void static ReadFileFrom(const std::string filePath, int chunkSize, int startOffset) {
        if (chunkSize <= 0) return;
	skipLine();
	std::ifstream inFile(filePath, std::ios::binary);
	if (!inFile) {
		std::cerr << "Error: could not open file." << std::endl;
		return;
	}
	inFile.seekg(startOffset);
	std::vector<char> buffer(static_cast<size_t>(chunkSize) + 1);
	if (inFile.read(buffer.data(), static_cast<std::streamsize>(chunkSize))) {
		if (inFile.get() == ' ') { 
			inFile.ignore(1);
		}
		int nextCharacter = inFile.peek();
		if (nextCharacter == EOF) return;
		if (static_cast<char>(nextCharacter) == '_') {
			inFile.ignore(1);
		}
		buffer[chunkSize] = '\0'; // null terminator
		std::cout << "Chunk: " << buffer.data() << std::endl;
	}
}`
