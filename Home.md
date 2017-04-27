Welcome to the ImageProcessing wiki!

Process to upload 1 or more files and have them stored in the server.  Need identification of User along with the file.

Details:
	1. 1 file per upload page 

	2. Types of files supported - images  various extensions - PNG, JPEG, TIFF, BMP and GIF.
	3. PNG is the format to be stored converted files
	4. Thumbnail (200*200), Medium size (600 *600), Large (1200* 1200)
	5. Size for each converted image file is configurable 
	6. Max size of the file configurable, default set to 1MB.
	7. Files stored as blobs in Azure - Upload BlobAsync
	8. Validation -
		a.  Image name under user should be unique, ( if validation fails revert with filename+ date + number as proposal to user)
		b. Image name - can only have char, space, -, ., @, _, (, )
		c. File extensions allowed - PNG, JPEG, TIFF, BMP and GIF
	9. NLS - not supported
	
	
	Unique ID - File ID+ FileName + User ID
	Use angularJS supported File uploader library - angularFileUpload
	
	Scalability
	
	Usability
	
	
	
	Architectural components - 
	
	 UI - https://github.com/nervgh/angular-file-upload
		Use angularJS supported File uploader library - angularFileUpload
	
	
	Provided stubs -
	Controller
	Table Entity
	
	
	APIs - 
	Azure blob storage - Use to store the original file and 3 converted files
	Document DB storage - Use to store the File details and address
	
