Welcome to the link-1 wiki!
// my_list1.c 
#include "list1.h" 
#include <stdio.h> 
#include <stdlib.h>
#include <string.h>

//Linux内核中双向链表的经典实现
struct person 
{ 
    int age; 
    char name[20];
    struct list_head list; 
};

int main(int argc, char* argv[]) 
{ 
    struct person *pperson; 
    struct person person_head; 
    struct list_head *pos, *next; 
    int i;

    // 初始化双链表的表头 
    INIT_LIST_HEAD(&person_head.list); 

    // 添加节点
    for (i=0; i<6; i++)
    {
        pperson = (struct person*)malloc(sizeof(struct person));
        pperson->age = (i+1)*10;
        sprintf(pperson->name, "%d", i+1);
        // 将节点链接到链表的末尾 
        // 如果想把节点链接到链表的表头后面，则使用 list_add
        list_add_tail(&(pperson->list), &(person_head.list));
    }

    // 遍历链表
    printf("==== 1st iterator d-link ====\n"); 
    list_for_each(pos, &person_head.list) 
    {
        pperson = list_entry(pos, struct person, list);
        printf("name:%-2s, age:%d\n", pperson->name, pperson->age);
    }

    // 删除节点age为20的节点
    printf("==== delete node(age:20) ====\n");
    list_for_each_safe(pos, next, &person_head.list)
    {
        pperson = list_entry(pos, struct person, list);
        if(pperson->age == 20)
        {
            list_del_init(pos);
            free(pperson);
        }
    }
    
    // 把age为60的节点替换成age为70的节点 
    printf("==== replace node(age:60) to 70 ====\n");
    list_for_each_safe(pos, next, &person_head.list)
    {    
        pperson = list_entry(pos, struct person, list);
        if(pperson->age == 60)
        {
            struct person * temp_person = (struct person*)malloc(sizeof(struct person));
            temp_person->age = 70;
            sprintf(temp_person->name, "%d", 7);
            list_replace(&(pperson->list),&(temp_person->list));
            free(pperson);
            pperson = NULL;
        }
    }
    
    // 再次遍历链表
    printf("==== 2nd iterator d-link ====\n");
    list_for_each(pos, &person_head.list)
    {
        pperson = list_entry(pos, struct person, list);
        printf("name:%-2s, age:%d\n", pperson->name, pperson->age);
    }
    
    
    // 反向遍历链表
    printf("==== 3nd iterator d-link with reversed ====\n");
    list_for_each_prev(pos, &person_head.list)
    {
        pperson = list_entry(pos, struct person, list);
        printf("name:%-2s, age:%d\n", pperson->name, pperson->age);
    }
    
    // 释放资源
    list_for_each_safe(pos, next, &person_head.list)
	{
        pperson = list_entry(pos, struct person, list); 
        list_del_init(pos); 
        free(pperson); 
    }
     
	 return 0;
}