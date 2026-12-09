# scikit-learn cheat sheet (Python for data science: Python, NumPy, pandas, Matplotlib, Seaborn, scikit-learn)

Free cheat sheet by Omar Koryakin. PDF version: [scikit-learn-cheat-sheet.pdf](scikit-learn-cheat-sheet.pdf). Full course: [Python for Data Science and Machine Learning from Scratch](https://www.udemy.com/course/python-and-data-science/?referralCode=96288778ED4409DAC96D).

```text
scikit-learn
CHEAT SHEET
Machine learning with one pattern for every model: split, fit, predict, score.
The data
from sklearn.datasets import load_breast_cancer
X, y = load_breast_cancer(return_X_y=True, 
as_frame=True)
X is the table of features, y the column to predict.
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y)
Keep a test set the model never sees. stratify keeps class shares
equal.
Fit, predict, score
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import make_pipeline
model = make_pipeline(StandardScaler(), 
LogisticRegression(max_iter=1000))
A pipeline joins the steps; the scaler learns from training data
only.
model = model.fit(X_train, y_train)
pred = model.predict(X_test)
proba = model.predict_proba(X_test)[:, 1]
The fit step learns, predict answers, predict_proba gives
probabilities.
from sklearn.metrics import accuracy_score, 
confusion_matrix, classification_report
accuracy_score(y_test, pred)
confusion_matrix(y_test, pred)
Accuracy and where the mistakes are.
print(classification_report(y_test, pred))
Precision, recall and F1 per class.
Common models (same fit and predict)
from sklearn.linear_model import LinearRegression
Predict a number.
from sklearn.neighbors import KNeighborsClassifier
Vote of the k nearest examples. Scale the features first.
from sklearn.tree import DecisionTreeClassifier
If-then rules; limit max_depth to avoid overfitting.
from sklearn.ensemble import RandomForestClassifier
forest = RandomForestClassifier(n_estimators=300, 
random_state=42).fit(X_train, y_train)
forest.feature_importances_[:5]
Many trees voting; feature_importances_ shows what mattered.
from sklearn.svm import SVC
Support vector machine; kernel="rbf" for curved boundaries.
from sklearn.cluster import KMeans
from sklearn.decomposition import PCA
No labels: groups (KMeans) and fewer dimensions (PCA).
Checking and tuning
from sklearn.model_selection import cross_val_score
cross_val_score(model, X_train, y_train, cv=5).mean()
Average score over 5 splits: steadier than one split.
from sklearn.model_selection import GridSearchCV
search = GridSearchCV(make_pipeline(StandardScaler(), 
KNeighborsClassifier()),
    {"kneighborsclassifier__n_neighbors": [3, 5, 11]}, 
cv=5).fit(X_train, y_train)
search.best_params_
Try settings, keep the best. Step name + two underscores +
setting.
from sklearn.metrics import mean_absolute_error, 
r2_score
For number predictions: average error and share explained.
Preparing features
from sklearn.preprocessing import OneHotEncoder, 
MinMaxScaler
from sklearn.impute import SimpleImputer
Categories to columns, scale to 0..1, fill missing values.
from sklearn.compose import ColumnTransformer
prep = ColumnTransformer([("num", StandardScaler(), 
["mean radius", "mean texture"])])
prep.fit_transform(X_train).shape
Different steps for different columns.
Python for Data Science · Omar Koryakin
Every example on this sheet was run and works as written.
```
