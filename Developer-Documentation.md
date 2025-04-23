This document outlines how to set up a development environment for [Tracker](https://github.com/d4thomas/CS690-FinalProject) to run and test the application, contribute code, and create a new release.

## SDKs and Tools

Ensure the following tools are installed on your development machine:
- [.NET SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
- [Git](https://git-scm.com/)
- A terminal or command line interface

## Cloning the Repository

To get started with the source code, run the following command to clone the repository:

```bash
git clone https://github.com/d4thomas/CS690-FinalProject.git
cd CS690-FinalProject
```

## Testing

To run the tests that are included in the solution, run the following command:

```bash
dotnet test
```

## Running

To run the Tracker application locally:

```bash
dotnet run --project TrackerUI
```

The `TrackerUI` project is the user-facing console application, while `TrackerService` provides the logic and tests are in `TrackerTesting`.

## Development and Contribution

### Create a New Branch

Always work on a new branch for any feature or bugfix:

```bash
git checkout -b my-new-feature
```

### Make Your Changes

Edit or add code in the appropriate project (`TrackerUI` or `TrackerService`). Ensure any new logic is covered by tests (`TrackerTests`) where applicable.

### Commit and Push

```bash
git add .
git commit -m "Add feature: my new feature"
git push origin my-new-feature
```

### Create a Pull Request

Go to the GitHub repository and open a Pull Request from your branch to `main`.


## Making a Release

- **Update version numbers** in `TrackerUI.csproj` and/or `TrackerService.csproj` if applicable.
- **Build the project**:

```bash
dotnet publish TrackerUI -c Release -o ./publish
```

- **Zip the output folder**:

```bash
cd publish
zip -r Tracker.zip .
```

- **Create a new release** on [GitHub Releases](https://github.com/d4thomas/CS690-FinalProject/releases):
   - Tag the release (e.g., `v1.1.0`)
   - Add release notes
   - Upload the `Tracker.zip` file

## Project Structure

```
CS690-FinalProject/
│
├── .guthub/workflows   # GitHub Workflows
├── TrackerUI/          # Console UI application
├── TrackerTests/       # Application tests
├── TrackerService/     # Core logic
├── Tracker.sln         # Solution file
└── README.md           # Project README
```

## Issues

Open an [Issue](https://github.com/d4thomas/CS690-FinalProject/issues) on GitHub.