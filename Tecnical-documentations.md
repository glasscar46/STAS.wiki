## Table of Contents

- [Installation](#installation)
- [Requirements](#Requirements)
  - [Functional Requirements](#Functional-Requirements)
  - [Non-Functional Requirements](#Non-Functional-Requirements)
- [Usage](#usage)
- [System Architecture](#system-architecture)
- [Components](#components)
  - [Sample Types](#sample-types)
  - [Annotation Types](#annotation-types)
  - [Stopping Conditions](#stopping-conditions)
  - [Sample Selectors](#sample-selectors)
  - [Model Interface](#model-interface)
  - [Streamlit GUI](#streamlit-gui)
- [Extending the Annotation System](#Extending-the-Annotation-System)
- [Contributing](#contributing)
- [License](#license)

## Requirements
### Functional Requirements
- #### Annotation Process Management:

  - The system must manage the iterative annotation process, including sample selection, model fine-tuning, annotation generation, and validation.
  - The system must validate annotations and track their status (valid or invalid).
  - The system must evaluate and track the completion of each iteration.
  - The system must evaluate stopping conditions to determine when the annotation process should stop.
  - The system must persist the experiment state, including iteration details, sample annotations, and model states.
- #### Iteration Management:

  - The system must be capable of running multiple iterations (up to a configurable maximum).
  - The system must process samples in each iteration, fine-tune the model, generate annotations, and validate them.
  - The system must be able to handle the transition between iterations, ending one iteration and starting another as needed.

- #### Model Fine-Tuning:

  - The system must fine-tune the model based on annotated samples before generating annotations.
  - The fine-tuning process should be handled asynchronously to prevent blocking the main process.
- #### Annotation Validation:

  - The system must allow for the validation of annotations (marking them as valid or invalid).
  - The system should store both validated annotations and their status.
- #### Evaluation of Stopping Conditions:

  - The system must evaluate stopping conditions after each iteration and determine if the process should be concluded based on predefined rules (e.g., maximum iterations, completion of annotations).
- #### Metric Evaluation:

  - After completing the annotation process, the system should evaluate the quality of generated annotations using predefined metrics.
The system should save evaluation metrics in a structured format (e.g., JSON).

### Non-Functional Requirements

- #### Performance:

  - The system should handle large volumes of data efficiently. The iteration process should be parallelized to maximize throughput without overloading the system.
  - The system must handle annotation and model fine-tuning in a background thread to ensure the main process remains responsive.
- #### Scalability:

  - The system should be scalable, able to handle different sample sizes and multiple iterations. It should be capable of working with growing datasets and evolving annotation needs.

- #### Reliability:

  - The system must ensure the persistence of annotation and model data, even if an error occurs. Annotations should not be lost during the process.
  - The system should handle errors gracefully and continue operating even after failures, such as database issues or unavailable samples.

- #### Extensibility:
  - The system should be easily extensible to support new stopping conditions, metrics, or model types without significant changes to the core logic.
  - The system should support the addition of new features, such as additional validation methods or different sample selection strategies.

- #### Security:
  - The system should secure access to the database and model data, ensuring that sensitive information is not exposed.


## Installation

To install and use the annotation system, follow these steps:

1. **Clone the repository**:

   ```bash
   
   git clone https://github.com/glasscar46/stas.git
   cd stas
   ```

2. **Install dependencies**:

   You can install the required dependencies using `pip`:

   ```bash
   pip install -r requirements.txt
   ```

3. **Install Streamlit**:

   Since the system uses Streamlit for the GUI, make sure you have Streamlit installed:

   ```bash
   pip install streamlit
   ```

4. **Configure the system**:

   The system is configured through a `config.yaml` file. You need to define various parameters, such as the sample class to use, the stopping conditions, and other model configurations.

## Usage

### Running the Streamlit Application

To run the Streamlit web interface, use the following command:

```bash
streamlit run api/ui.py
```

This will start the Streamlit app and open it in your browser, where you can interact with the system. The GUI allows you to log in, view annotations, validate them, and upload datasets directly.

### Configuring the System

The system can be configured through a `config.yaml` file. The configuration includes various options for managing the annotation process, sample selection, and stopping conditions.

Here’s an example of the configuration:

```yaml
database-name: 'stas'
connection-string: 'mongodb://localhost:27017'
max-iterations: 10
sample-size: 100
sampleClass: 'SequenceToSequenceSample'
modelName: 'NERModel'
Selector: 'RandomSampleSelector'
master-email: 'admin@email.com'
master-password: 'admin@email.com'
secret-key: 'example-secretkey'
metrics: 
  - None
```

### Authentication and User Roles

The system supports user authentication through the Streamlit interface. Users must log in to manage annotations or upload datasets. The login process is based on the user's credentials (username and password), which are stored in the database.

### Uploading Datasets

You can upload datasets in CSV or JSON format directly through the Streamlit interface. This can be done on the **"Upload Dataset"** page in the GUI. The dataset can be marked as annotated (part of a golden set) or not annotated.

## System Architecture


![image](https://github.com/user-attachments/assets/48298b51-abda-4f87-bba8-6ce9402e6d10)
### System Architecture Overview

The diagram illustrates the system architecture for an annotation framework designed to automate and streamline data annotation workflows. The architecture is organized into layers and components, emphasizing modularity, scalability, and extensibility.

---

### **Core Layer**

At the center of the architecture lies the **Core Layer**, which defines the interfaces and key classes essential for the framework. These elements provide the foundation for interactions between various system components:

1. **ISample**: 
   - Represents the core structure for a sample (e.g., text, image, or sequence) to be processed.
   - Serves as the central unit that connects other components.

2. **IMetric**:
   - Defines evaluation metrics for annotation and model performance.

3. **IModel**:
   - Provides the interface for models that support annotation tasks, such as classification or sequence labeling.

4. **ISampleSelector**:
   - Governs the selection of samples for annotation or further processing based on criteria.

5. **IAnnotation**:
   - Encapsulates annotation logic for various types of data (e.g., text classification, sequence labeling).

6. **ILogger**:
   - Manages logging functionalities to track operations and debug issues.

7. **IStopCondition**:
   - Determines termination criteria for processes like training or annotation loops.

8. **Serializable**:
   - Supports data serialization and deserialization for storage or transfer.

---

### **Functional Components**

Surrounding the core layer are functional components that interact with the core classes and implement specific system functionalities:

1. **Annotator**:
   - Handles the execution of annotation tasks, leveraging models and sample selectors.

2. **Iteration**:
   - Manages the iterative process of model training and sample annotation.

3. **SampleFactory**:
   - Creates instances of specific sample types such as `TextClassificationSample` or `SequenceClassificationSample`.

4. **Samples**:
   - Specialized implementations of `ISample`, tailored for specific tasks:
     - **TextClassificationSample**: Designed for text classification tasks.
     - **SequenceClassificationSample**: Handles sequence-based tasks like Named Entity Recognition (NER).
    - Implement one for your specific task

---

### **Data Handling Layer**

The **Data Handling Layer** ensures seamless data management and configuration:

1. **DatasetLoader**:
   - Responsible for loading datasets into the system for processing.

2. **ConfigLoader**:
   - Parses and loads configuration settings required for system operation.

3. **MongoDAO**:
   - Provides database access and data persistence using MongoDB.

---

### **Controller Layer**

The **AnnotationController** serves as the system orchestrator:
- Coordinates between different components to execute workflows.
- Ensures smooth interaction between the application and annotation logic.

---

### **Application Layer**

The **Application Layer** is the interface for users or external systems interacting with the framework. It provides:
- APIs for initiating annotation tasks.
- Monitoring and management tools to oversee the workflow.

---

### **Key Features**

- **Modularity**: The framework is designed with clearly defined interfaces to support easy extension and customization.
- **Scalability**: Capable of handling large datasets and iterative workflows.
- **Extensibility**: Allows the addition of new sample types, models, and metrics with minimal disruption.

---

This architecture ensures the system is robust, maintainable, and adaptable to a wide variety of annotation and machine learning tasks.

The architecture of the Annotation System follows a modular design, with key components:
## Components

### Sample Types

1. **TextClassificationSample**: A sample for text classification tasks, containing a text and a classification annotation (`ClassificationAnnotation`).
2. **SequenceToSequenceSample**: A sample for sequence labeling tasks, containing a text and a sequence of span-based labels (`SequenceLabelAnnotation`).

### Annotation Types

1. **ClassificationAnnotation**: Represents annotations for text classification tasks. The label is a single value (e.g., "positive", "negative").
2. **SequenceLabelAnnotation**: Represents annotations for sequence labeling tasks. The label is a list of tuples, where each tuple contains a start index, an end index, and a label.

### Stopping Conditions

1. **AcceptanceRateCondition**: A stopping condition based on the acceptance rate of annotations. The process stops when the acceptance rate meets or exceeds a given threshold.

### Sample Selectors

1. **RandomSampleSelector**: A sample selector that selects samples randomly from the pool of unannotated samples.

### Model Interface

The models that annotate samples must implement the `IModel` interface. Models are expected to:
- **finetune**: Fine-tune the model using annotated data.
- **generateAnnotation**: Generate annotations for a given set of samples.

## Streamlit GUI

The **Streamlit GUI** serves as the front-end interface for users (annotators, administrators) to interact with the annotation system. It provides an intuitive and user-friendly experience for managing the annotation process, validating annotations, and uploading datasets.

### Features of the Streamlit UI

- **Login Page**: Allows annotators to log in using their credentials.
- **Dashboard**: After logging in, users are presented with a dashboard where they can:
  - Start or restart the annotation process.
  - View the current iteration details, such as the number of pending samples and the status of the process.
- **Annotation Validation**: Users can view and validate annotations (accept or reject them). Annotations are displayed based on their type (e.g., sequence labeling or classification).
- **Dataset Upload**: Annotators can upload new datasets in CSV or JSON format and save them to the database. The dataset can be marked as annotated or unannotated.
- **Logout**: Users can log out, which clears their session state and redirects them back to the login page.

### Key Functions in the UI

1. **Manage Process**: 
   - Start or restart the annotation process.
   - View iteration statistics, such as the number of samples, the number of pending validations, and overall progress.
   
2. **Annotation Validation**: 
   - View pending annotation samples.
   - Accept or reject annotations based on their accuracy.

3. **Upload Dataset**: 
   - Upload datasets in CSV or JSON format.
   - Choose whether the dataset is annotated or unannotated.

4. **Login/Logout**: 
   - Annotators must log in to access annotation tasks.
   - The logout functionality clears the session state and returns the user to the login screen.

### Streamlit UI Flow

1. **Login**: Annotators log in with their username and password.
2. **Manage Process**: Users can initiate or restart the annotation process and view iteration details.
3. **Annotation Validation**: Users can validate and manage pending annotations.
4. **Upload Dataset**: Annotators can upload new datasets to the system.
5. **Logout**: Annotators can log out, clearing their session.

## Extending the Annotation System

The **Annotation System** is designed with flexibility and extensibility in mind, allowing you to easily add new features, sample types, annotation methods, stopping conditions, or even custom user interfaces. Below are some of the key ways you can extend and customize the system to fit your specific needs.

### 1. **Adding New Sample Types**

The system supports multiple types of samples (e.g., `TextClassificationSample`, `SequenceToSequenceSample`). If you need to add support for additional sample types (such as for new machine learning tasks), you can extend the `ISample` interface and implement your own sample class.

**Steps to add a new sample type:**
- Define a new class that implements the `ISample` interface. 
- Implement the necessary methods such as `deserialize()` to convert raw data into your sample type and `get_sample_type()` to define its characteristics.
- Update the `SampleFactory` to include your new sample type, allowing it to be selected dynamically based on the configuration.

**Example**:
```python
from i_entities import ISample
from annotation import SequenceLabelAnnotation

class MyNewSample(ISample):
    def __init__(self, text):
        self.text = text
        self.labels = SequenceLabelAnnotation()  # Example annotation type
    
    @classmethod
    def deserialize(cls, data):
        return cls(data['text'])
    
    def get_sample_type(self):
        return 'MyNewSampleType'
```

### 2. **Adding New Annotation Types**

If your project involves a different kind of annotation (e.g., multiple-choice labeling, sentiment analysis), you can add custom annotation types by creating new classes that implement the `IAnnotation` interface.

**Steps to add a new annotation type:**
- Define a new annotation class that extends the `IAnnotation` interface.
- Implement methods like `get_value()`, `get_annotation_name()`, and any additional methods specific to your task.
- Update the relevant sample type class to use this new annotation class.

**Example**:
```python
from i_entities import IAnnotation

class SentimentAnnotation(IAnnotation):
    def __init__(self, sample_id, label, annotator_id=None, iteration_id=None, is_valid=False):
        super().__init__(sample_id, label, annotator_id, iteration_id, is_valid)
    
    @classmethod
    def get_annotation_name(cls) -> str:
        return "Sentiment"
    
    def get_value(self):
        return self.label
```

### 3. **Customizing Sample Selection Strategies**

The system provides a `SampleSelector` interface that allows you to define custom strategies for selecting samples for annotation (e.g., random selection, uncertainty sampling). You can extend the sample selection mechanism by adding new selectors.

**Steps to add a new sample selector:**
- Define a new class that implements the `ISampleSelector` interface.
- Implement the `select()` method to define your custom selection logic (e.g., select the least confident samples, or samples that are most uncertain).
- Update the `SelectorFactory` to include your new selector, ensuring that it can be dynamically chosen based on configuration.

**Example**:
```python
from i_entities import ISampleSelector
from random import Random

class UncertaintySampleSelector(ISampleSelector):
    def select(self, sample_size=100):
        samples = self.dao.getPendingSamples()
        # Custom logic to select uncertain samples
        uncertain_samples = [s for s in samples if s.is_uncertain()]
        return uncertain_samples[:sample_size]
```

### 4. **Customizing Stopping Conditions**

The system supports different stopping conditions, such as stopping based on the acceptance rate of annotations. You can add custom stopping conditions that determine when the annotation process should be halted.

**Steps to add a new stopping condition:**
- Define a new class that implements the `IStopCondition` interface.
- Implement the `evaluate()` method to determine whether the stopping condition has been met.
- Update the configuration (`config.yaml`) to include your new stopping condition type.

**Example**:
```python
from i_entities import IStopCondition

class IterationCountStopCondition(IStopCondition):
    def evaluate(self, iteration_id: Any) -> bool:
        max_iterations = self.params.get('max_iterations', 10)
        current_iteration = self.dao.getIteration(iteration_id)
        return current_iteration.count >= max_iterations
```

### 5. **Integrating with External Models**

The system is designed to integrate with external machine learning models that can generate annotations (e.g., NLP models for text classification). You can extend the system by implementing your own `IModel` interface for a specific model.

**Steps to integrate a custom model:**
- Define a model class that implements the `IModel` interface.
- Implement the `generateAnnotation()` method to use the model to generate annotations for new samples.
- Optionally, implement the `finetune()` method to fine-tune the model on newly annotated data.

**Example**:
```python
from i_entities import IModel

class MyCustomModel(IModel):
    def finetune(self, samples):
        # Fine-tune the model on the given samples
        pass

    def generateAnnotation(self, sample):
        # Generate annotation for a given sample
        return "Positive"  # Example output
```

### 6. **Extending the Streamlit UI**

You can customize the **Streamlit UI** to add additional pages, visualizations, or functionality to suit your project’s needs.

**Steps to extend the UI:**
- Modify the `Application` class to add new pages or views.
- Use Streamlit's built-in functions (`st.write()`, `st.button()`, `st.selectbox()`, etc.) to create custom widgets for the new features.
- Ensure that the new features interact with the backend, such as interacting with the database or calling existing methods to process annotations.

**Example**:
```python
class Application:
    def __init__(self):
        self.config = ConfigLoader('config.yaml')
        self.dao = MongoDAO(self.config.get('connection-string'), self.config.get('database-name'))
        self.controller = AnnotationController(self.dao, self.config)

    def display_summary(self):
        st.header("Process Summary")
        # Display overall statistics, such as number of samples annotated, validation rate, etc.
        stats = self.dao.getAnnotationStats()
        st.write(stats)

    def main(self):
        page = st.sidebar.selectbox("Select Page", ["Annotation", "Summary"])
        if page == "Annotation":
            self.display_annotations()
        elif page == "Summary":
            self.display_summary()
```

### 7. **Implementing Custom User Roles and Permissions**

The system currently supports basic user authentication, but you can extend it by adding different user roles and permissions. For example, you could differentiate between **admin** users who can modify the annotation process and **annotators** who can only validate annotations.

**Steps to implement roles and permissions:**
- Extend the `Annotator` class to include roles (e.g., `admin`, `annotator`).
- Modify the login logic to check the user role.
- Implement role-based access control in the Streamlit UI to show different options for different user types.

**Example**:
```python
class Annotator:
    def __init__(self, email, password, role="annotator"):
        self.email = email
        self.password = password
        self.role = role  # New role attribute

    def is_admin(self):
        return self.role == "admin"
```

### 8. **Adding Additional Data Formats**

Currently, the system supports dataset uploads in CSV and JSON formats. If you need to support other formats (e.g., Excel, XML), you can extend the **DatasetLoader** class to handle these formats.

**Steps to add support for new formats:**
- Update the `DatasetLoader` class to include logic for parsing new file types (e.g., Excel, XML).
- Implement custom parsing functions for the new formats (e.g., `pandas.read_excel()` for Excel files).
- Modify the dataset upload interface in the Streamlit UI to allow users to select the new file type.

---

### Conclusion

The **Annotation System** is highly modular and can be easily extended to accommodate various needs and tasks. Whether you need to add new sample types, annotation strategies, stopping conditions, or even integrate with external models, the system provides a flexible architecture for doing so. Additionally, the **Streamlit GUI** offers a straightforward way to interact with the system, and you can customize the interface to fit the specific workflow of your annotation process.

If you have a specific use case that requires additional functionality, feel free to extend any of the core components or add new ones to make the system fit your needs.


## Contributing

We welcome contributions to the Annotation System. If you have an idea for a feature or have found a bug, please feel free to submit an issue or create a pull request.

1. Fork the repository.
2. Create a new branch (`git checkout -b feature/feature-name`).
3. Make your changes.
4. Commit your changes (`git commit -am 'Add new feature'`).
5. Push to the branch (`git push origin feature/feature-name`).
6. Create a new pull request.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE.md) file for details.
