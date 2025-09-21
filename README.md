def read_file(filename):
    try:
        with open(filename, "r") as f:
            return f.read()
    except FileNotFoundError:
        return "File not found."

if __name__ == "__main__":
    content = read_file("note.txt")
    print(f"File content:\n{contenart}")
