<img src='https://user-images.githubusercontent.com/1423657/147935343-598c7dfd-1412-4bad-9ac6-636994810443.png' style="margin-left:-10px" width=220><br>

# Prometheus Remote Write

**cLoki** implements experimental support for the Prometheus Remote Write API _(Protobuf WriteRequest format)_

### API Endpoints
- [x] `api/v1/prom/remote/write`
- [x] `api/prom/remote/write` _(alias)_

![image](https://user-images.githubusercontent.com/1423657/150554482-988b5ccf-225c-4919-bc31-6fa18bef6f53.png)

### Usage

Stored Metrics can be accessed using the cloki _(unwrap_value)_ function 

![image](https://user-images.githubusercontent.com/1423657/150602556-2306aebc-3d5c-4226-af85-ed3614798222.png)
