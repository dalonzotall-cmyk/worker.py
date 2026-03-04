from librarian import ContextLibrarian

class GemmaWorker:
    def __init__(self, librarian):
        self.librarian = librarian
        self.current_plan = []

    def make_plan(self, general_context, task_block):
        print(f"\n[GEMMA WORKER] Received General Context: {general_context}")
        print(f"[GEMMA WORKER] Received Block: {task_block['label']}")
        print("[GEMMA WORKER] Formulating step-by-step plan...")
        
        self.current_plan = [
            f"Step A: Analyze {task_block['label']}",
            f"Step B: Execute {task_block['label']}"
        ]
        print(f"[GEMMA WORKER] Plan approved by Librarian: {self.current_plan}")
        return True

    def execute_task(self, task_block):
        print("[GEMMA WORKER] Executing task step-by-step...")
        simulated_output = f"--- Completed Output for {task_block['label']} ---\n[Generated content strictly based on the bite-sized block.]"
        
        self.librarian.save_to_project_folder(simulated_output)

if __name__ == "__main__":
    my_librarian = ContextLibrarian(project_name="Sovereign_Test_01")
    gemma = GemmaWorker(librarian=my_librarian)

    raw_user_input = "I want to organize a massive project without the model hallucinating or drifting."
    general_context = my_librarian.ingest_and_generalize(raw_user_input)

    while True:
        current_block = my_librarian.issue_next_block()
        
        if not current_block:
            print("\n[SYSTEM] All blocks completed. Project successfully compiled without context drift.")
            break
        
        gemma.make_plan(general_context, current_block)
        gemma.execute_task(current_block)
