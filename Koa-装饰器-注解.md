Welcome to the documentation wiki!
```javaScript
/*
 * @Author: Summer
 * @LastEditors: Summer
 * @Description: 装饰器: 该功能生效与代码编译期，运行期没有，开发期也没有
 * @Date: 2021-06-29 11:05:32 +0800
 * @LastEditTime: 2021-07-02 13:09:58 +0800
 * @FilePath: \mall\server\utils\annotate.ts
 */


import utils from ".";
import constants from "../dbc/constants";
import redis from "../dbc/redis"
import KoaRouter from "koa-router";
import lodash from "lodash"
import { Context, Next } from "koa";

const CACHE_KEY = "mall-cache"

function Key(target: Object, name: string, id: string) {
    return `${CACHE_KEY}:${target.constructor.name}:${name}:${id}`
}
function loggerStr(cname:string, mname:string, time:number){
    return `[${utils.NOW_TIME_STRING}][${cname}][${mname}][${Date.now() - time}ms]`
}
/**
 * 数据缓存
 * @param table 表名
 * @param ex 有效期默认 1 天
 * @returns 
 */
export function CacheSave(ex: number = constants.ONE_DAY) {
    return function (target: Object, name: string, descriptor: PropertyDescriptor) {
        let value = <Function>descriptor.value;
        descriptor.value = async function (...args: any[]) {
            let result = await value.apply(target, args);
            result && redis.setObject(Key(target, name, result.id), result, ex);
            return result;
        }
    }
}

/**
 * @param ex 默认一个小时，持续查询会延长缓存时间
 * @returns 
 */
export function CacheFind(ex: number = constants.AN_HOUR) {
    return function (target: Object, name: string, descriptor: PropertyDescriptor) {
        let value = <Function>descriptor.value;
        descriptor.value = async function (...args: any[]) {
            let key = Key(target, name, args.join(""));
            let result = (await redis.getObject(key)) || (await value.apply(target, args));
            result && redis.setObject(key, result, ex);
            return result;
        }
    }
}
/**
 * 删除缓存
 * @returns 
 */
export function CacheDelete() {
    return function (target: Object, name: string, descriptor: PropertyDescriptor) {
        let value = <Function>descriptor.value;
        descriptor.value = async function (id: number, ...args: any[]) {
            let result = await value.apply(target, args);
            redis.client.del(Key(target, name, id + ""));
            return result;
        }
    }
}


/**
 * 日志打印
 * @param name 
 * @returns 
 */
export function Logger(target: Object, name: string, descriptor: PropertyDescriptor) {
    let value = <Function>descriptor.value;
    descriptor.value = async function (...args: any[]) {
        let time = Date.now();
        let result = null;
        try {
            result = await value.apply(target, args)
        }
        finally {
            console.log(loggerStr(target.constructor.name, name, time), JSON.stringify({ In:args, Out:result}));
        }
        return result;
    }
}

/**
 * 利用装饰器将打了标记的方法自动加入路由
 * @param constructor 
 * @returns 
 */
export function Controller<T extends { new(...args: any[]): {} }>(constructor: T) {
    return class extends constructor {
        constructor(...args: any[]){
            super()
            let that = <KoaRouter><unknown>this;
            for(let index of lodash.keys(lodash.get(this, "Filter")).sort()) {
                let name: string = lodash.get(this, `Filter.${index}`);
                let value: Function = lodash.get(this, name);
                name && that.use(value.bind(this));
            }
            for (let name in lodash.get(this, "tags") || {}) {
                let value: Function = lodash.get(this, name);
                let getPath = lodash.get(this, `tags.${name}.get`);
                let postPath = lodash.get(this, `tags.${name}.post`);
                if (getPath) {
                    that.get(getPath, value.bind(this))
                }
                if (postPath) {
                    that.post(postPath, value.bind(this))
                }
            }

            lodash.unset(this, "tags");
            lodash.unset(this, "Filter");
        }
    }
}

/**
 * 标记路由方法
 * @param path 
 * @returns 
 */
export function GET(path: string) {
    return function (target: any, name: string, descriptor: PropertyDescriptor) {
        lodash.set(target, `tags.${name}.get`, path);
    }
}

/**
 * 标记路由方法
 * @param path 
 * @returns 
 */
export function POST(path: string) {
    return function (target: any, name: string, descriptor: PropertyDescriptor) {
        lodash.set(target, `tags.${name}.post`, path);
    }
}

function createBody(ms:number = 0, data:any = {}, msg:string = "OK", code:number = 200){
    return { data, code, msg, ms }
}

async function handleRouter (target: object, handle: Function, propertyKey:string, ctx: Context, next: Next) {
    let body = null;
    let params:any[] = [], paramKey = `RequestParams.${propertyKey}`, headerKey = `RequestHeaders.${propertyKey}`;
    // 自动获取 @RequestParam 指定的参数
    if(lodash.has(target, paramKey)) {
        for(let name in lodash.get(target, paramKey)){
            let { index, isNull } = lodash.get(target, paramKey + "." + name);
            let value = lodash.get(ctx, "request.body." + name) || lodash.get(ctx, "request.query." + name) || lodash.get(ctx, "params." + name);
            if(!isNull && lodash.isEmpty(value)) {
                body = [500, `${ctx.URL.pathname}: 请求参数 [${name}] 不能为空`];
                break;
            }
            else params[index] = value;
        }
    }
    // 自动获取 @RequestHeader 指定的参数
    if(!body) if(lodash.has(target, headerKey)) {
        for(let name in lodash.get(target, headerKey)){
            let { index, isNull } = lodash.get(target, headerKey + "." + name);
            let value = ctx.headers[name];
            if(!isNull && lodash.isEmpty(value)) {
                body = [500, `${ctx.URL.pathname}: 请求头参数 [${name}] 不能为空`];
                break;
            }
            else params[index] = value;
        }
    }
    let time = Date.now();
    if(!body) {
        try {
            params.push(ctx);
            body = await handle.apply(target, params);
        } catch (error) {
            console.error(loggerStr(target.constructor.name, propertyKey, time), error);
            body = [500, "系统正在加载中..."];
        }
    }
    let process_time:number = Date.now() - time;
    if(lodash.isArray(body) && lodash.isNumber(body[0]) && lodash.isString(body[1])){
        ctx.status = [400, 401, 500, 403].includes(body[0]) && body[0] || 200;
        ctx.body = createBody(process_time, {}, body[1], body[0]);
    }
    else if(lodash.isString(body)){
        if(body.startsWith(constants.URL_REDIRECT)){
            ctx.redirect(body.substr(constants.URL_REDIRECT.length + 1));
        }
        else { ctx.body = createBody(process_time, {}, body); await next(); }
    }
    else {
        ctx.body = createBody(process_time, body);
        await next();
    }
}

/**
 * 规范接口出参格式
 * 方法返回 [code:number, msg:string] 这种数组则是错误信息
 * 返回其他值这是正常返回 { data, code, msg, process_time }
 * 返回的字符串如果是 redirect:/login 就会自动重定向到 /login
 * @param target 
 * @param propertyKey 
 * @param descriptor 
 */
export function ResponseBody(target: any, propertyKey: string, descriptor: PropertyDescriptor) {
    let oldFunc = <Function>descriptor.value;
    // 替换原有的方法
    descriptor.value = async function (ctx: Context, next: Next) {
        await handleRouter(target, oldFunc, propertyKey, ctx, next);
    }
}


/**
 * 自动获取请求参数标记
 * @param name
 * @param isNull 是否允许参数为空
 */
export function RequestParam(name: string, isNull:boolean = false){
    return function(target: Object, propertyKey: string, parameterIndex: number){
        lodash.set(target, `RequestParams.${propertyKey}.${name}.index`, parameterIndex);
        lodash.set(target, `RequestParams.${propertyKey}.${name}.isNull`, isNull);
    }
}
/**
 * 自动获取请求头参数标记
 * @param name 
 * @param isNull 是否允许参数为空
 * @returns 
 */
export function RequestHeader(name: string, isNull:boolean = false){
    return function(target: Object, propertyKey: string, parameterIndex: number){
        lodash.set(target, `RequestHeaders.${propertyKey}.${name}.index`, parameterIndex);
        lodash.set(target, `RequestHeaders.${propertyKey}.${name}.isNull`, isNull);
    }
}
/**
 * 请求过滤器
 * @param index 这个是过滤器的顺序，值越小越先执行
 * @param uris 需要过滤的 URL 列表, 不传就是默认过滤该路由对象下所有的url
 * @returns 
 */
export function Filter(index:number = 0, uris: string[] = []){
    return function (target: any, propertyKey: string, descriptor: PropertyDescriptor) {
        lodash.set(target, `Filter.tag`, propertyKey);
        let oldFunc = <Function>descriptor.value;
        // 替换原有的方法
        descriptor.value = async function (ctx: Context, next: Next) {
            if(uris.length && !uris.some(url => ctx.URL.pathname.startsWith(url))) return await next();
            await handleRouter(target, oldFunc, propertyKey, ctx, next);
        }
        lodash.set(target, `Filter.${index}`, propertyKey);
        lodash.unset(target, `Filter.tag`);
    }
}
```