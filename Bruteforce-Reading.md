At line 32, u will see

`void static BruteforceReading(const std::string filePath) {
	std::ifstream file(filePath);
	if (!fileExists(filePath)) {
		std::cerr << "Unable to find file\n";
	        if (!file.is_open()) {
			std::cerr << "Error opening file\n";
		}
	}

	std::string line;
	while (std::getline(file, line)) {
		std::cout << line << "\n";
	}

	if (line.empty()) {
		std::cout << "File is empty." << std::endl;
	}
}`

Bruteforce reading means reading the raw data all in 1 go.

`void static BruteforceReading(const std::string filePath)`
This functions returns nothing `void`.

`const std::string filePath` gets the location of the file in the file explorer, and checks if the file exists in the said location. 
If it cannot find the said file within the address the function will exit. 

(In the future ill ensure that the file will go outside of the address location and check for the regions outside of the said folder). The Function also exists when it is unable to open the file 
`		if (!file.is_open()) {
			std::cerr << "Error opening file\n";
		}`

`std::string line;`
	`while (std::getline(file, line)) {`
		`std::cout << line << "\n";`
	`}`

The function then gets the 1 row of data and prints it. `std::getline(file, line)` It will look for another row and replace the said row with the current data via the while loop. 