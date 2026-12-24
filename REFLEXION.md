# Reflections on the MLOps labs

## Lab 3: experiment tracking with MLflow

### Which model is the best? Can you prove it?

Yes. Each trial is now recorded in MLflow with its parameters and four metrics, so the comparison no longer depends on what I remember from the notebook. Sorting the runs by F1 gives trial-1 and trial-3 at the top (accuracy 0.99, F1 0.889), while trial-2 drops to an F1 of 0.333 even though its accuracy is still 0.96. F1 is the right metric here: only 19 of the 500 customers leave, so a model that always answers "stays" would already reach a high accuracy. The proof is the run history itself, which is dated and can be opened by anyone in the interface or with `read_runs.py`.

### Can you give back exactly the model of Trial 1?

Yes. MLflow stores the model of every run, so it is no longer lost when `model.pkl` is overwritten. With the run identifier, `mlflow.sklearn.load_model("runs:/<run_id>/model")` reloads exactly that model. I did this with `reload_model.py`, and the reloaded model made a prediction for a new customer.

### Can a classmate reproduce your work on another machine?

Partly. The code is on GitHub, and each run records its parameters and the library versions it used. The data can be regenerated with `generate_data.py`, which uses a fixed seed. However, `mlflow.db` and `mlruns/` are not in Git, so a classmate has to run the scripts again to get their own history. Their Python version and operating system may also differ from mine. An identical environment is only guaranteed with Docker, in Labs 5 and 6.

## Lab 4: model registry and API

### How do we officially designate the model to use?

With the Model Registry. `register_model.py` takes the best run by F1, registers it under the name `churn-model` and puts the `champion` alias on that version. Any code can then load the official model with `models:/churn-model@champion`, without knowing a run identifier or a version number.

### How can an application use the model?

Through the API. `app.py` loads the champion once at startup and exposes two routes: `/health` to check that the API is running, and `/predict`, which receives a customer as JSON and returns 0 or 1 with a message. Pydantic checks the input, so a wrong value such as an age written as text is rejected with a 422 error. `test_api.py` tests the two predictions and this error.

### What happens when we change champion?

We only move the alias. `move_alias.py` moved `champion` to version 2 and then back to version 1, and neither the API nor the client code changed. The API loads the model only at startup, though, so it has to be restarted to use the new champion.
