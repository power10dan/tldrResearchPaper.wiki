## Grobid Docker Setup

Download and install Docker for your specific operating system: https://www.docker.com/

Instructions on how to set up and run a Grobid docker container can be found here: https://grobid.readthedocs.io/en/latest/Grobid-docker/

Here is the gist of it though:

Obtain a copy of the Grobid container.
`docker pull lfoppiano/grobid:0.4.4`

Run the container
`docker run -t --rm -p 8080:8080 lfoppiano/grobid:0.4.4`

Check that the container is running by opening `http://localhost:8080/`

In order to update the django view to use the docker container, make the following changes to 'views.py'.

Below is an example of the FileUploadView using the new docker container.

    import requests

    class FileUploadView(APIView):
        parser_classes=(MultiPartParser,)
    
        def post(self, request, filename, format=None):
            fileUploaded = request.body
            # need to include b in front of comma due to the string being binary
            newString = fileUploaded.split(b',')
            path = settings.MEDIA_DOCS + filename
            permission_classes = (isAdminOrReadOnly, )
            with open(path, 'wb') as fileopened:
                fileopened.write(base64.decodestring(newString[1]))
            fileopened.close()

            print("Connecting to Grobid server")
            inputDir = settings.MEDIA_DOCS
            outputDir = settings.XML_DOCS
            url = 'http://localhost:8080/processFulltextDocument'
            response = requests.post(url,files={'input':open(path,'rb')})
        
            with open(outputDir+filename[:-4]+'.fulltext.tei.xml','w') as outputFile:
                outputFile.write(response.text)
            print("Grobid Finished")
            summarize(outputDir+filename[:-4]+'.fulltext.tei.xml',filename[:-4],[])
            return Response(status=204)

