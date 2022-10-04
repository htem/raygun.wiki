Keep in mind, our default `build_system()` is:
```python
def build_system(self):
        self.setup_networks()
        self.setup_model()
        self.setup_optimization()
        self.setup_datapipes()
        self.setup_trainer()
```
## Example Config: CARE

### `networks_types`:
> `lorem`: Ipsum

### `networks_kwargs`:
> `lorem`: Ipsum

### `model_types`:
> `lorem`: Ipsum

### `model_kwargs`:
> `lorem`: Ipsum

### `optimization_types`:
> `lorem`: Ipsum

### `optimization_kwargs`:
> `lorem`: Ipsum

### `datapipes_types`:
> `lorem`: Ipsum

### `datapipes_kwargs`:
> `lorem`: Ipsum

### `trainer_types`:
> `log_dir`: specifies relative directory to save tensorboard files to during training.

### `trainer_kwargs`:
> `log_dir`: specifies relative directory to save tensorboard files to during training.
