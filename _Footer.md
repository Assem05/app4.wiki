package main 

import (
       "log"
       "net/http"
)


func home(w http.ResponseWriter, r *http.Request) {
w.Write([]byte("Привет из  Snippetbox"))
}


func showSnippet(w http.ResponseWriter, r *http.Request) {
w.Write([]byte("Отображение заметки..."))

func createSnippet(w http.ResponseWriter, r *http.Request) {
w.Write([]byte("Форма для создания новой заметки..."))
}

func main() {

mux := http.NewServeMux()
