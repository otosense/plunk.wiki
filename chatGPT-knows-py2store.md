I asked chatGPT to write a `py2store` (included github link) store to interface with Azure blob storage. 
This is what it gave me:


```python
from azure.storage.blob import BlobServiceClient, BlobClient, ContainerClient
import py2store

# Retrieve the connection string for the storage account.
connection_string = "your_storage_account_connection_string"

# Create a BlobServiceClient object using the connection string.
blob_service_client = BlobServiceClient.from_connection_string(connection_string)

# Create a ContainerClient object for the container.
container_client = ContainerClient.from_connection_string(connection_string, container_name="my-container")

# Create the container if it does not exist.
container_client.create_container()

# Define a class that implements the py2store interface for Azure Blob Storage.
class AzureBlobStore(py2store.base.Store):
    def __init__(self, container_client):
        self.container_client = container_client

    def __iter__(self):
        # Yield the names of all blobs in the container.
        for blob in self.container_client.list_blobs():
            yield blob.name

    def __getitem__(self, key):
        # Retrieve the contents of the blob with the specified key.
        blob_client = BlobClient.from_connection_string(
            connection_string, container_name="my-container", blob_name=key
        )
        return blob_client.download_blob().readall()

    def __setitem__(self, key, value):
        # Upload the specified value to the blob with the specified key.
        blob_client = BlobClient.from_connection_string(
            connection_string, container_name="my-container", blob_name=key
        )
        blob_client.upload_blob(value)

# Create an AzureBlobStore object.
# store = AzureBlobStore(container_client)

# # Store and retrieve a blob from Azure Blob Storage.
# store["my-blob"] = b"Hello, World!"
# print(store["my-blob"])
```

Note: I tried asking it to use `dol` (with github link) first, but confused it with a different package. 
I also asked it to use `streamlitfront` to make a simple app. Also failed at that. 
My guess is that `py2store` is older so it had time to pick it up in it's learning? That or it filtered github scraping to a minimum of stars? 

What ever it is, it's an indication that if we not only open source, but have our tools be known enough that chatGPT can pick it up, we can have it help us in our dev.

Below is a modified (but still not tested) version of what I was going for:

```python
from azure.storage.blob import BlobServiceClient, BlobClient, ContainerClient
import py2store


class AzureBlobStore(py2store.base.Store):
    """A class that implements a ``py2store`` interface for Azure Blob Storage."""
    def __init__(self, connection_string, container_name):
        # Create a BlobServiceClient object using the connection string.
        blob_service_client = BlobServiceClient.from_connection_string(
            connection_string
        )
        # Create a ContainerClient object for the container.
        container_client = ContainerClient.from_connection_string(
            connection_string, container_name=container_name
        )
        # Create the container if it does not exist.
        container_client.create_container()
        
        self._blob_service_client = blob_service_client
        self.container_name = container_name
        self.container_client = container_client

    def __iter__(self):
        """Yield the names of all blobs in the container."""
        for blob in self.container_client.list_blobs():
            yield blob.name

    def __getitem__(self, k):
        """Retrieve the contents of the blob with the specified key ``k``."""
        blob_client = BlobClient.from_connection_string(
            connection_string, container_name=self.container_name, blob_name=k
        )
        return blob_client.download_blob().readall()

    def __setitem__(self, k, v):
        """Upload the specified value ``v`` to the blob with the specified key ``k``."""
        blob_client = BlobClient.from_connection_string(
            connection_string, container_name=self.container_name, blob_name=k
        )
        blob_client.upload_blob(v)
```

