#include<stdio.h>
#include<stdlib.h>
#include<stdint.h>
#include<unistd.h>
#include<fcntl.h>

typedef uint8_t lv_ll_node_t;

typedef struct{
	uint32_t n_size;
	lv_ll_node_t *head;
	lv_ll_node_t *tail;
}lv_ll_t;

#define LL_NODE_META_SIZE (sizeof(lv_ll_node_t*) + sizeof(lv_ll_node_t*))
#define LL_PREV_P_OFFSET(ll_p)  (ll_p->n_size)
#define LL_NEXT_P_OFFSET(ll_p)  (ll_p->n_size + sizeof(lv_ll_node_t*))



static void node_set_prev(lv_ll_t* ll_p, lv_ll_node_t* act, lv_ll_node_t*prev)
{
	if(act == NULL)return;//cannot set the prev node of NULL
	uint8_t* act8 = (uint8_t*)act;
	act8 += LL_PREV_P_OFFSET(ll_p);
	lv_ll_node_t ** act_node_p = (lv_ll_node_t**)act8;
	lv_ll_node_t ** prev_node_p = (lv_ll_node_t**)&prev;
	*act_node_p = *prev_node_p;

}


static void node_set_next(lv_ll_t* ll_p, lv_ll_node_t* act, lv_ll_node_t*next)
{
	if(act == NULL)return;//cannot set the prev node of NULL
	uint8_t* act8 = (uint8_t*)act;
	act8 += LL_NEXT_P_OFFSET(ll_p);
	lv_ll_node_t ** act_node_p = (lv_ll_node_t**)act8;
	lv_ll_node_t ** next_node_p = (lv_ll_node_t**)&next;
	*act_node_p = *next_node_p;

}




void _lv_ll_init(lv_ll_t* ll_p, uint32_t node_size)
{
	ll_p->head = NULL;
	ll_p->tail = NULL;

	//round the size up to 8
	node_size = (node_size + 7) & (~0x07);
	ll_p->n_size = node_size;

}


void * _lv_ll_ins_head(lv_ll_t* ll_p)
{
	lv_ll_node_t * n_new;
	n_new = malloc(ll_p->n_size + LL_NODE_META_SIZE);

	if(n_new != NULL)
	{
		node_set_prev(ll_p,n_new,NULL);//no prev. before the new head
		node_set_next(ll_p,n_new,ll_p->head);//after new comes the old head

		if(ll_p->head != NULL)//if there is old head the before it goes the new
		{
			node_set_prev(ll_p,ll_p->head,n_new);
		}

		ll_p->head = n_new;//set the new head in the dsc.
		if(ll_p->tail == NULL)
		{
			ll_p->tail = n_new;
		}
	}
	return n_new;
}

int main(int argc,char* argv[])
{
	//printf("it is %d\n",LL_NODE_META_SIZE);
	printf("it is %d\n",sizeof(uint8_t*));
	return 0;
}
